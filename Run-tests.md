Here is the command to run tests (`{user}` is your config file name, dev by default):

    make -f config/{user} test
    
Or with the `check` target, which runs `flake8` and `test`:

    make -f config/{user} check

To run a specific test:

    .build/venv/bin/nosetests c2corg_ui/tests/views/test_summit.py

To see the debug output:

    .build/venv/bin/nosetests -s
