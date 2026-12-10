---
layout: quote
zoom: 1.2
---

# Type Error

The Type Error Problem

````md magic-move {lines:true}
```python {*|1}
name = input("What is your name? ")
num_chars = len(name)
print("Your name has " + num_chars + " characters")
```

```python {1|2}
name = 'Muhammad'
num_chars = len(name)
print("Your name has " + num_chars + " characters")
```

```python {2}
name = 'Muhammad'
num_chars = len('Muhammad')
print("Your name has " + num_chars + " characters")
```

```python {2|3}
name = 'Muhammad'
num_chars = 8
print("Your name has " + num_chars + " characters")
```

```python {3}
name = 'Muhammad'
num_chars = 8
print("Your name has " + 8 + " characters")
```

```python {3}
name = 'Muhammad'
num_chars = 8
print("Your name has " + 8 + " characters")          # TypeError
```

```python
name = input("What is your name? ")
num_chars = len(name)
print("Your name has " + num_chars + " characters")   # TypeError
```
````

<v-click>

**ERROR!** You can't concatenate a string with an integer.

</v-click>


---
layout: quote
zoom: 1.2
---

# Type Error

Fix it by either type conversion or by using an f-string

````md magic-move {lines:true}
```python {*|1|2|3}
name = input("What is your name? ")
num_chars = len(name)
print("Your name has " + num_chars + " characters")
```

```python {3}
name = input("What is your name? ")
num_chars = len(name)
print("Your name has " + str(num_chars) + " characters")
```

```python {3,4}
name = input("What is your name? ")
num_chars = len(name)
print("Your name has " + str(num_chars) + " characters")    # Works !
print(f"Your name has {num_chars} characters")              # Also works!
```

````


---
layout: quote
zoom: 1.3
---


# Checking Data Types

Use the `type()` function to check the type of a value:

```python
type("Hello")    # <class 'str'>
type(123)        # <class 'int'>
type(3.14)       # <class 'float'>
```
