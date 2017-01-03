Crane can use [Unison](https://www.cis.upenn.edu/~bcpierce/unison/) to make Docker for Mac sync files really fast. You will need `unison` and `unison-fsmonitor` on your system.

## Installation

```
$ brew install unison
```
At the moment, version 2.48.4 is required. Check with `unison -version`. Additionally, you will need [unox](https://github.com/hnsl/unox):
```
# This is dependency for unox
$ pip install MacFSEvents

# unox is unison-fsmonitor script for Mac
$ curl -o /usr/local/bin/unison-fsmonitor -L https://raw.githubusercontent.com/hnsl/unox/master/unox.py
$ chmod +x /usr/local/bin/unison-fsmonitor
```

## Note

On Linux or MacOSX, you might have to
- Add in your `/etc/hosts` `<Docker IP> localhost`
- Get the IP address of your docker host:

```
$ docker-machine ip MACHINE_NAME
```