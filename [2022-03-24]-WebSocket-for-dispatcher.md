## Background ##

Historically NNI manager uses anonymous pipes for IPC with HPO tuner, and named pipes for IPC with NAS strategy.

It uses different mechanisms due to the booting order:

  - For HPO, tuner is a child process of NNI manager. Node.js `child_process` library provides the ability to create anonymous pipes and pass them to children, which works well.
  - For NAS, strategy is the parent process of NNI manager. Unfortunately, Python do not have such library to create anonymous pipe for children processes. So we have to find another way.

Named pipe, at first glance, is the most similar replacement of anonymous pipe. However, it turns out to be really problematic.

The biggest problem is that named pipe is platform dependent. Named pipes in Windows and POSIX have totally different behaviors. And it is a pain to program and debug with low level Windows APIs.

## WebSocket ##

WebSocket, on the other hand, is a well defined standard and is supported by all modern systems and languages, which fills the world with rainbows and unicorns.

Since WebSocket is also a stream based channel, the high level NNI protocol has no need to change.

IPC between NNI manager and process works in this way:

  1. Define a WebSocket URL.
  2. NNI manager initiates a WebSocket server (on top of the REST server) to serve the URL.
  3. Python client wait NNI manager to boot, and then connects to the URL.
  4. Everything is done. Now they can do duplex communication.

The only difference between HPO and NAS is that:

  1. Tuner connects in `__main__`.
  2. Strategy connects after `Experiment.start()`.

## In Future ##

Dispatcher and "reusable" TrialKeeper now use exactly the same mechanism.
They can, and should, share the same infrastructure library, just picking different URLs.