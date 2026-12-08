---
layout: quote
---

# Practice Challenge: Slices to Pizzas

Calculates how many pizzas to order for a party.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/150184f698a1?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>



---
layout: quote
zoom: 1.3
---


# Starting code:
    
```python
# Step 1: Ask how many people are coming (int)

# Step 2: Ask how many slices each person eats (int)

# Step 3: Calculate total slices needed

# Step 4: Each pizza has 8 slices - calculate pizzas needed (round up!)

# Step 5: Print the party plan with formatting

```

---
layout: quote
zoom: 1.15
---


    
# Solution:
 ````md magic-move {lines:true}
```python {*|4}
import math

# ask for the input
people = int(input("How many people? "))
slices_per_person = int(input("Slices per person? "))

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {4}
import math

# ask for the input
people = int("5")
slices_per_person = int(input("Slices per person? "))

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {4|5}
import math

# ask for the input
people = 5
slices_per_person = int(input("Slices per person? "))

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {5}
import math

# ask for the input
people = 5
slices_per_person = int("3")

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {5|8}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {8}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 5 * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {8}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 5 * 3
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {8|9}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {9}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 15 // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {9|10}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {10}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 15 % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {10|11}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {11}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = math.ceil(15 / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {11}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = math.ceil(1.875)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {11|16}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {16|17}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: 5")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {17|18}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: 5")
print(f"Total slices needed: 15")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {18}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: 5")
print(f"Total slices needed: 15")
print(f"That means 1 full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {18|19}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: 5")
print(f"Total slices needed: 15")
print(f"That means 1 full pizza(s) and extra 7 slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```

```python {19|*}
import math

# ask for the input
people = 5
slices_per_person = 3

# do the math
total_slices = 15
full_pizzas = 1
slices = 7
pizzas_needed = 2

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: 5")
print(f"Total slices needed: 15")
print(f"That means 1 full pizza(s) and extra 7 slice(s)")
print(f"Pizzas to order: 2")
```

```python
import math

# ask for the input
people = int(input("How many people? "))
slices_per_person = int(input("Slices per person? "))

# do the math
total_slices = people * slices_per_person
full_pizzas = total_slices // 8
slices = total_slices % 8
pizzas_needed = math.ceil(total_slices / 8)

# display the results
print()
print("=== PIZZA PARTY PLAN ===")
print(f"Guests: {people}")
print(f"Total slices needed: {total_slices}")
print(f"That means {full_pizzas} full pizza(s) and extra {slices} slice(s)")
print(f"Pizzas to order: {pizzas_needed}")
```
````