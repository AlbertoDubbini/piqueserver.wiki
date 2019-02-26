# Project Plan

## Refactoring

Based on SRS, code/refactor file extension.py in order to meet the [requirements](https://github.com/AlbertoDubbini/piqueserver/wiki/Software-Requirements-Specifications).

In details:
# Refactor plan

- Functions we want
    1. load_script(config)
        - parameters: config
        - return: list of modules
    2. apply_scripts(scripts, config)
        - parameters: a list of modules/scripts and config
        - return: protocol and connection class
    3. check_scripts(scripts)
        - parameters: a list of script names
        - return: True if a script is only applied once otherwise false


## Testing the refactored code

It's good practice (and also criteria for P+) to trace existing and new test cases to the requirements. In order to maintain coherence with the repo structure, we should create a file named `test_extension.py` and put it in the `tests/piqueserver` directory. 
- Requirement #1: write a **new unit test** that, given a script name load a script and assert that the returned module is loaded properly. _Done_: `test_load_script()`
- Requirement #2: write a **new unit test** that applies the script of a given script module and then assert that the resulting class has some of the desired properties. _Done_: `test_apply_scripts()`
- Requirement #3: move the **old unit test** `test_checkscripts()` from file `test_server.py`.
- Requirement #4: write a **new unit test** that use a name for game mode, check it and then assert if the result is as expected. _Done_: `test_check_game_mode()`