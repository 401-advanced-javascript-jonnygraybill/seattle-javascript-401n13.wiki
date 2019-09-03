### Socket.IO

* Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

#### Rooms

* Within each namespace, you can also define arbitrary channels that sockets can join and leave.

* Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id. This makes it easy to broadcast messages to other sockets.

* Upon disconnection, sockets leave all the channels they were part of automatically, and no special teardown is needed on your part.