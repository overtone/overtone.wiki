At this point we assume that you have [[installed Overtone|Installing Overtone]] and [[started a REPL|Starting a REPL]]. You should be in the position where you see the following on your terminal:

    =>

Clojure is sitting there waiting for your next command, silent and obediently. What shall we ask of it? Well, if we wish it to make our speakers sing out the glorious swelling flush of powerful angelic wings rushing by, we need to load up an Overtone environment and connect to an scsynth server. So, let's get cracking.

### OS-specific setup

SuperCollider must be installed.

* __Linux__ - [[Installing and Starting Jack]]
* __Windows__ - No extra steps necessary.
  * If you have trouble connecting to a server, check in TaskManager that there are no zombie `scsynth.exe` processes, since they will block the port needed for `(connect-server)`. You also need to start a fresh repl after a failed connection attempt.
* __OS X__ - No extra steps necessary.

### Connecting to a Server

In order to connect to a server we need to do two separate steps. First we need to tell Clojure to load up an Overtone environment and once we've done that we need to connect to a server. To load up Overtone in the REPL issue:

    => (use 'overtone.core)

We now have access to all of Overtone's functionality, only most of it is useless without a synthesis engine to actually make sound. To connect to one we need to either connect to an already running server or we need to boot one ourselves and then connect to it. Overtone makes both of these options simple, however you need to ensure you've already manually installed SuperCollider. If not, head here: http://supercollider.sourceforge.net/ and install a version for your architecture. 

**If you're running Linux, make sure that the `scsynth` executable is in your `PATH`.**

As mentioned, before you connect you need to choose whether you want to boot a new server or connect to an existing server.

#### Explicitly boot a server from within Overtone

* call `(boot-external-server)`

#### Connect to a currently running server

* make sure your server is running. (If you're using the standard SuperCollider distribution this will mean booting the 'localhost' server). 
* find out which port the server is listening on (this is typically `57110` for the SuperCollider localhost server)
* call `(connect-server 57110)` (replacing the port with the specific port you wish to use.)
* If the server is on a different machine use `(connect-server "192.168.1.23" 57110)` substituting the appropriate hostname and port number.

### What next?

Head over to [[Getting Started]] to learn how to make some radical sounds.