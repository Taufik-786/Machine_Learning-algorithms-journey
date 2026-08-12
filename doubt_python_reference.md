| Target | Example | What You Get |
| --- | --- | --- |
| **Class** | ``help(str)`` | Shows class docstring, methods, attributes |
| **Class Method** | ``help(str.upper)`` | Shows method signature + docstring |
| **Module** | ``import ``math; ``help(math)`` | Lists all functions/constants in the module |
| **Function** | ``def ``f(x): ``...; ``help(f)`` | Shows function signature + docstring |
| **Built-in Function** | ``help(len)`` | Documentation for built-in |
| **Package** | ``import ``numpy; ``help(numpy)`` | Overview of package + submodules |
| **Directory (object instance)** | ``help(obj)`` | Shows methods/attributes of that instance’s class |

# On a class
help(dict)

# On a class method
help(dict.get)

# On a module
import math
help(math)

# On a built-in function
help(len)

# On your own function
def greet(name):
    """Return a greeting message."""
    return f"Hello, {name}"

help(greet)

Not exactly — `help()` doesn’t just “return a string.”  

Here’s the subtlety:  

- **`help()` prints to the console** using Python’s built‑in pager. It shows documentation, signatures, and available attributes.  
- It **returns `None`**, not a string. That’s why if you try to assign it like `x = help(str)`, you’ll see `x` is `None`.  

Example:

```python
>>> x = help(str.upper)
Help on built-in function upper:

upper(...) method of builtins.str instance
    Return a copy of the string converted to uppercase.

>>> print(x)
None
```

So:  
- If you just want to **read documentation interactively**, `help()` is perfect.  
- If you want to **capture the docstring as a string**, use `.__doc__` or `inspect.getdoc()`.  

```python
print(str.upper.__doc__)          # "Return a copy of the string converted to uppercase."
import inspect
print(inspect.getdoc(str.upper))  # Same result, but safer for custom objects
```

---

✨ In short:  
- `help()` → prints info, returns `None`.  
- `.__doc__` / `inspect.getdoc()` → actually give you the docstring as a string you can store or manipulate.  



💡 Tip:

help() internally uses the object’s __doc__ attribute.

If you want more programmatic control (like extracting signatures or source code), use the inspect module.

For quick exploration, dir(obj) + help(obj.method) is a powerful combo.