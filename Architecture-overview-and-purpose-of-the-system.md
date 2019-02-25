# Architectural overview

The two main modules are Pyspades and Piqueserver / "Feature Server". The initial design-thoughts was to keep the Pyspades module as the server implementation, as well as making up for a generic AoS protocol. The Piqueserver module would then respond to a feature server for any kind of specialization. Today the structure is unclear though, it is not possible to clearly distinguish between the two modules. The current directions for module responsibilities are shown in the schematic below.

![](https://i.imgur.com/9xT9tJZ.png)



TODO: Classes overview