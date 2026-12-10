---
layout: quote
---

# Exercise: Split the Bill

Calculates how much each person pays when splitting a bill with tip among multiple people.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/48d33be3ecf1?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>



---
layout: quote
zoom: 1.2
---
  
# Instructions

1. Ask for the bill amount
2. Ask for the tip percentage
3. Ask for the number of people
4. Calculate the tip amount
5. Calculate the total (bill + tip)
6. Calculate payment per person
7. Print results

---
layout: quote
zoom: 1.3
---
  
# Starting code:
    
```python
# Step 1: Ask for the bill amount (convert to float)

# Step 2: Ask for the tip percentage (convert to float)

# Step 3: Ask for the number of people

# Step 4: Calculate the tip amount

# Step 5: Calculate the total (bill + tip)

# Step 6: Calculate payment per person

# Step 7: Print results with 2 decimal places

```

---
layout: quote
zoom: 1.3
---
  
# Solution:
    
```python
bill = float(input("bill: $"))
tip_percent = float(input("Tip percentage: "))
people = int(input("How many people? "))

tip_amount = tip_percent / 100 * bill 
total_with_tip = bill + tip_amount
per_person = total_with_tip / people

print()
print(f"Tip amount: {tip_amount:.2f}")
print(f"Total with tip: ${total_with_tip:.2f}")
print(f"Each person pays: ${per_person:.2f}")
```


<v-click>
[MODIFY] Add a line that shows what the tip would be at 15%, 18%, and 20%.
</v-click>