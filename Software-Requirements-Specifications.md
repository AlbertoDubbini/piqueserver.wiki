# Software Requirements Specifications

## 1. Introduction

### 1.1 Purpose

The purpose of this SRS is to guide a process of refactoring on an existing code module.

### 1.2 Scope

The product we want to build is a module, in the following called "Extension", through carrying out a refacoring on an existing module "Server".  
These modules belong to an open-source project "[piqueserver](https://github.com/piqueserver/piqueserver): An Ace of Spades 0.75 server based on PySnip".

### 1.3 References

This SRS are derived based on:

- [conversation](https://github.com/piqueserver/piqueserver/issues/166) with developers that worked/are working at the project;
- [documentation](https://piqueserver.readthedocs.io/en/latest/index.html) provided by the developers, in particular the [extensions architecture](https://piqueserver.readthedocs.io/en/latest/architecture.html#extension-scripts) part that has been written specifically to help with this refactoring process;
- [source code of the piqueserver package](https://github.com/piqueserver/piqueserver/tree/master/piqueserver), with special focus on the file [./server.py](https://github.com/piqueserver/piqueserver/blob/master/piqueserver/server.py) (the one mostly interested by the refactoring).

## 2. Overall description

### 2.1 Product perspective

The Extension module will be a part of the piqueserver package and it will be visible and available to all other modules, through a simple import statement. Therefore it's important to design a good interface to comunicate with other actors of the software.  
The 2 most important classes in the package are the `Connection` class that represents a player connected to the server (defined in `player.py`) and the `Protocol` class that represents the server itself (defined in `server.py`).  
This refactoring process is especially critical and tricky becasue it affects the `server.py` file, responsible for the core logic of the whole piqueserver package. More in particular the object of the refactoring is the way "extension scripts" are handled (at least lines 73-87, 940-990). Extension scripts are the main way to modify the piqueserver's behavior. There can be 2 different kinds of scripts (that work in similar way):

- regular extension script;
- game mode script: they require an additional attribute game_mode (CTF or TC) in the Protocol class.

Despite of the implementation (more details can be found in the references), all the scripts implement a funciton named `apply_script` that takes a protocol, a connection and a configuration in order to return the protocol and the connection with the new feature implemented by the script.

### 2.2 Product Functions

The new module Extension is meant to solve some issues that are intrinsic of the current implementation:

- extensions are meddled in the piqueserver internals, so scripts are likely to break if some substantial changes are made to any internals;
- scripts can't be loaded or unloaded after the server has been started;
- there's no clear API for scripts;
- the debugging is very hard.

As a consequence, the major functions the product aims to achieve are the following:

- make the scripts logic and the server logic more independent with each other;
- define a better API for scripts' handling;
- clean up the code.

### 2.3 Constraints

Since the nature of the process of refactoring, there are a lot of design/implementation constraints. Thus, even if it's good practice not to include details on design/implementation in a requirement, here it's hard to define requirements that are completely independent from the implementation. On the contrary some of them explicitely consists of properties strictly related to the implementation.

## 3. Specific Requirements

The following requiremnts are ranked by importance and the ID is assigned accordingly. Each requirement must also include a title and a description, while the other fields of eventual interest are added as appropriate, case-by-case.

### Requirement #1 : Extension module

- ID: 1
- Title: Extension module
- Description: All the functionalities oriented to scripts handling are included in the Extension module and no more in the Server module.
- Constraints: The new file implementing the Extension module shoul be called `extension.py`.

### Requirement #2: Load the scripts

- ID: 2
- Title: Load the scripts.
- Description: The Extension module is able to load all the script modules in a safe way. This requires to implement also some error handling feature. This functionality must be implemented for both the regular extension scripts (#2.1) and game mode scripts (#2.2).
- Interface:
  - Input: The configuration (that contains also the list of regular scripts and the game mode script).
  - Output: The loaded scripts modules.

### Requirement #3: Apply the scripts

- ID: 3
- Title: Apply the scripts
- Description: The Extension module is able to apply a set of scripts modules in order to build the desired Protocol and Connection class. This functionality must be implemented for both the regular extension scripts (#3.1) and game mode scripts (#3.2).
- Interface:
  - Input: The scripts modules.
  - Output: The Protocol and Connection class resulting after scripts are applied.

### Requirement #4: Regular extension scripts validation

- ID: 4
- Title: Regular extension scripts validation.
- Description: The Extension module is able to check if scripts were included multiple times in a list of scripts names.
- Interface:
  - Input: The scripts names.
  - Output: A boolean representing the result of the validation.

### Requirement #5: Game mode script check

- ID: 5
- Title: Game mode script check.
- Description: The Extension module is able to check if a game mode is valid with respect to the expected attribute game_mode (CTF or TC).
- Dependencies: This requirement can be implemented togheter with the requirements #2.2 and #3.2.