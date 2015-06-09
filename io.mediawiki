# utilities
* '''io-cat''': concatenate or merge to stdout multiple input streams: tcp, pipes, files, etc
* '''io-publish''': publish an input stream to multiple streams: tcp, pipes, files, etc
* '''udp-client''': a trivial udp receiver, since netcat and socat don't seem to handle udp very well; deprecated, use '''io-cat'''
* '''zero-cat''': a simple wrapper for a few widely used zmq streams