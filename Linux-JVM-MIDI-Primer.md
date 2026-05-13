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

