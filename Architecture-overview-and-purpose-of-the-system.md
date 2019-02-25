# Architectural overview

The two main modules are Pyspades and Piqueserver (Feature Server). The initial design-thoughts was to keep the Pyspades module as the server implementation, as well as making up for a generic AoS protocol. The Piqueserver module would then respond to a feature server for any kind of specialization. Today the structure is unclear though, it is not possible to clearly distinguish between the two modules. The current directions for module responsibilities are shown in the following module decomposition view:

![](https://i.imgur.com/9xT9tJZ.png)


### The Piqueserver (Feature Server) Module

Moreover, the part that is connected to this project is the Piqueserver module responsible for specialization. A more detailed module decomposition is thereby the following:

![](https://i.imgur.com/0anRkJX.png)

The connection module is not responsible for a connection per se, but for a specific player (represented by the class player.py) connected to the server (represented by the class server.py). The server specifically handles configuration in the form of "scripts", and this is the part which will be refactored.

Within the Piqueserver there's also possible to add and use customized commands, these are handled by their own class commands.py but initialized by server.py.

