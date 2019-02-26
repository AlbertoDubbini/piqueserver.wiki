NotAFile said us to use the [Napoleon docstring syntax](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/).

More specifically I believe it makes sense to use Google style:
```python
def func(arg1, arg2):
    """Summary line.

    Extended description of function.

    Args:
        arg1 (int): Description of arg1
        arg2 (str): Description of arg2

    Returns:
        bool: Description of return value

    Raises:
        exception: Description of the exception

    """
    return True
```