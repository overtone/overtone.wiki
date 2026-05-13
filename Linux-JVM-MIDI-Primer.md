This is a follow-up to the [[Linux Audio Primer]], covering MIDI capabilities, and in particular receiving or sending MIDI from Java/Clojure.

When it comes to Linux support for MIDI, the story parallels the story for Audio. Over the years multiple subsystems have been created to deal with MIDI in increasingly sophisticated ways, with various degrees of backwards compatibility.

## OSS and ALSA

In the original Open Sound System world, MIDI devices were simply character devices under `/dev/midi*`, which could be opened for reading or writing, allowing a process to send or receive raw binary MIDI data. Only one process could open a given device at a time, and there was no notion of routing between processes.

When ALSA came around, a new API was introduced, the [ALSA Sequencer API](https://www.alsa-project.org/alsa-doc/alsa-lib/group___sequencer.html). A higher level C based API. Rather than dealing with raw bytes, it deals in events. It can flexible route between devices and processes, and it contains a queueing system for precise scheduling of MIDI events. You can interface with this API through `aconnect`

```
$ acconect -l
client 0: 'System' [type=kernel]
    0 'Timer           '
        Connecting To: 144:0
    1 'Announce        '
        Connecting To: 144:0
client 14: 'Midi Through' [type=kernel]
    0 'Midi Through Port-0'
client 32: 'Midi Fighter Twister' [type=kernel,card=4]
    0 'Midi Fighter Twister MIDI 1'
        Connecting To: 128:0
        Connected From: 128:0
client 128: 'midipipe' [type=user,pid=1557083]
    0 'midipipe        '
        Connecting To: 32:0
        Connected From: 32:0
client 144: 'PipeWire-System' [type=user,UMP-MIDI2,pid=3088]
    0 'input           '
        Connected From: 0:1, 0:0
client 145: 'PipeWire-RT-Event' [type=user,UMP-MIDI2,pid=3088]
    0 'input      
```

Being event based, you can directly send events to a port, or query a port and receive any queued events.

ALSA however also contains the ALSA Rawmidi API, for backwards compatibility with OSS. This means on a modern system you still have `/dev/midi*` devices, now managed by ALSA. They work as before under OSS, meaning only one application at a time can access them, and applications that are written for this layer can not be easily routed. The solution to this latter problem is `snd-virmidi`, a kernel module which offer virtual devices which bridge the Rawmidi and Sequencer API.

```
$ sudo modprobe snd-virmidi midi_devs=2
$ aconnect -l
...
client 36: 'Virtual Raw MIDI 5-0' [type=kernel,card=5]
    0 'VirMIDI 5-0     '
client 37: 'Virtual Raw MIDI 5-1' [type=kernel,card=5]
    0 'VirMIDI 5-1     '
```

## JACK

JACK introduced its own, separate MIDI system. As with Jack audio, the focus is on frame level precision, so as with JACK audio clients, you provide a processing callback, which reads or writes a ring buffer. This makes it a more tedious API to work with, but it allows for greater precision in scheduling.

JACK does its own MIDI routing, separate from ALSA, but by running `a2jmidid` you get a brigde between the two, exposing ALSA ports as JACK client ports. JACK patchbay applications will often show both types of MIDI connections.

## Pipewire

As is the case for audio, Pipewire sits on top of ALSA, and replaces JACK in a backwards compatible manner. The `a2jmidid` bridging functionality for ALSA Rawmidi clients is now built-in.

## JVM

The [javax.sound.midi package](https://docs.oracle.com/javase/8/docs/api/javax/sound/midi/package-summary.html) is the built-in way to deal with MIDI in Java/Clojure. It is pluggable, it looks on the class path for service providers which implement the right SPI (Service Provider Interface). For Linux there is a built-in SPI, based on ALSA Rawmidi. This means you get all the limitations of ALSA Rawmidi: exclusive device access, and no routing, unless you use virmidi or other bridge solutions. It also means that JVM applications don't show up in patchbay tools.

There are however a few alternatives.

[JNAJack](https://github.com/jaudiolibs/jnajack) makes the JACK client libraries directly accessible to the JVM. This way you can write your own JACK clients, handling both Audio, MIDI, and timecode signals. This is unonnected to javax.sound.midi, it's its own thing. The processing model is callback based, so it's a bit more tedious to work with, but it integrates flawlessly with other JACK/Pipewire software.

[casa.squid.jack](https://github.com/squidcasa/casa.squid.jack) is a Clojure wrapper around JNAJack, providing a more convenient and idiomatic way to write Jack clients for clojure

[jack-midi-spi](https://github.com/squidcasa/jack-midi-spi) is a javax.sound.midi SPI backed by JACK. It will show itself as a JACK client with default ports that you can connect to, and read/write to/from from Java/Clojure.

## Overtone

Overtone contains MIDI reading and writing facilities on top of javax.sound.midi. It will automatically open any devices at startup, and convert any messages it receives into Overtone events. It's not terribly well documented, but you find examples of use in the Overtone source tree. The main namespaces are `overtone.midi` (lower level) and `overtone.studio.midi` (higher level).

Since it uses javax.sound.midi, it normally uses the ALSA Rawmidi device, with all its limitations. That practically means that Overtone will not show up in your MIDI patchbay. Either use the bridge devices provided by Pipewire (or by a2jmidid/snd-virmidi if not yet on Pipewire), or use the jack-midi-spi.