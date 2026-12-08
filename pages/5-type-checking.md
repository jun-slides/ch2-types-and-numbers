---
layout: quote
zoom: 1.2
---

# Type Errors and Type Checking

The Type Error Problem

```python
num_chars = len(input("What is your name? "))
print("Your name has " + num_chars + " characters")
```

**ERROR!** You can't concatenate a string with an integer.

---
layout: quote
zoom: 1.3
---


# Checking Data Types

Use `type()` to check what type something is:

```python
print(type("Hello"))    # <class 'str'>
print(type(123))        # <class 'int'>
print(type(3.14))       # <class 'float'>
```

[TRY IT] What type is `type(len("Hello"))`? And what about `type(3.14)`?