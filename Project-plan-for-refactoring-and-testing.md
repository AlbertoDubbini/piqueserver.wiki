# Project Plan

## Refactoring

Based on SRS, code/refactor file extension.py in order to meet the [requirements](https://github.com/AlbertoDubbini/piqueserver/wiki/Software-Requirements-Specifications).

In details:
# Refactor plan

- Functions we want
    1. load_scripts(scripts, script_dir, script_type)
        - parameters: scripts: names of scripts to load, script_dir: directory of scripts, script_type: script or game_mode
        - return: list of modules
    2. load_scripts_regular_extension(scripts, script_dir)
        - Wrapper for regular scripts, will call load_scripts method with type script
        - parameters: scripts: names of scripts to load, script_dir: directory of scripts
        - return: list of modules
    3. load_script_game_mode(script_name, script_dir)
        - Wrapper for regular scripts, will call load_scripts method with type game_mode
        - parameters: scripts: names of scripts to load, script_dir: directory of scripts
        - return: list of modules
    4. apply_scripts(scripts, config, protocol_class, connection_class)
        - parameters: a list of modules/scripts, config, protocol_class to update, connection_class to update
        - return: protocol and connection class
    5. check_scripts(scripts)
        - parameters: a list of script names
        - return: True if a script is only applied once otherwise false
    6. check_game_mode(game_mode_name)
        - parameters: name of game mode
        - return: True if filename is not in ('ctf', 'tc')


## Testing the refactored code

It's good practice (and also criteria for P+) to trace existing and new test cases to the requirements. In order to maintain coherence with the repo structure, we should create a file named `test_extension.py` and put it in the `tests/piqueserver` directory. We should also create a `test_scripts` directory under directory `tests/piqueserver` here we whould place our test-scripts in order to test loading scripts in `test_extensions.py`. 
- Requirement #1: write a **new unit test** that, given a script name load a script and assert that the returned module is loaded properly. _Done_: `test_load_script()`
- Requirement #2: write a **new unit test** that applies the script of a given script module and then assert that the resulting class has some of the desired properties. _Done_: `test_apply_scripts()`
- Requirement #3: move the **old unit test** `test_checkscripts()` from file `test_server.py`. _Done_
- Requirement #4: write a **new unit test** that use a name for game mode, check it and then assert if the result is as expected. _Done_: `test_check_game_mode()`