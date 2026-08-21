A `ZeroDivisionError` occurs when you try to divide a number by zero. This is mathematically undefined, so an exception is raised to prevent the operation:

```py-cell
result = 10 / 0
```

# All Division-Related Operators Are Affected

Both the regular division operator (`/`{.python}) and floor division operator (`//`{.python}) raise ZeroDivisionError when dividing by zero:

```py-cell
print(10 / 0)   # ZeroDivisionError
```

```py-cell
print(10 // 0)  # ZeroDivisionError
```

The modulo operator (`%`{.python}) also raises this error:

```py-cell
print(10 % 0)   # ZeroDivisionError
```
