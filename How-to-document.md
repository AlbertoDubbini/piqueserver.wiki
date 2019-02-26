NotAFile said us to use the [Napoleon docstring syntax](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/).

More specifically we should use Google style documentation without types in docstring:
```python
def func(arg1, arg2):
    """Summary line.

    Extended description of function.

    Args:
        arg1: Description of arg1
        arg2: Description of arg2

    Returns:
        bool: Description of return value
    """
    return True
```

We can additionally add types explicitly in the function signature, but this is not necessary.