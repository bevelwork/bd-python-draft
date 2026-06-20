# Nested Comprehensions

List comprehensions are great — until you nest them. That's when they stop being clever and start being cruel.

## Two levels

Back at the ice cream shop. Say you have a list of cone kinds, each paired with a list of available flavors, and you want a flat list of every option:

```python
cones = ['sugar cone', 'waffle cone']
flavors = ['vanilla', 'mint', 'strawberry']
toppings = ['sprinkles', 'cherry', 'whipped cream']

# We could build our menu like this:
menu = []
for cone in cones:
    for flavor in flavors:
        for topping in toppings:
            menu.append(f'{flavor} {cone} with {topping}')
```

Okay, that's pretty straightforward if a bit nested — can we use a comprehension here?

```python
menu = [f'{flavor} {cone} with {topping}' for cone in cones for flavor in flavors for topping in toppings]
```

Well, that's a bit longer, but it's nice and concise, and avoids some whitespace nesting — but what if we go deeper?

[inception meme, dream in a dream, or star wars "kylo more" meme]()

```python
cones = ['sugar cone', 'waffle cone', 'traffic']
flavors = ['vanilla', 'mint', 'strawberry', 'chocolate']
toppings = ['sprinkles', 'cherry', 'whipped cream', 'top hat']

# We could build our menu like this:
menu = []
for cone in cones:
    if cone == 'traffic':
        continue
    for flavor in flavors:
        if flavor == 'chocolate':
            continue
        for topping in toppings:
            if topping == 'top hat':
                continue
            menu.append(f'{flavor} {cone} with {topping}')
```

What would the list comprehension look like here?

```python
menu = [f'{flavor} {cone} with {topping}' for cone in cones for flavor in flavors for topping in toppings if cone != 'traffic' and flavor != 'chocolate' and topping != 'top hat']
```

You can see where this might get a bit cumbersome. Different folks draw the line to different places. But to my taste, I like comprehensions for "one level" of work/decision, and grab a traditional loop.

> [!zach] I often am working on teams of folks that have various different backgrounds and specifically experience in writing `Python`. I try not to use Python-isms to the extreme you might otherwise, as the plain loop primitives are pretty much always familiar regardless of background.

## Assignment

The bottle of __for__getfulness is beginning to wear off, but you're not quite there yet. The shop needs every valid spell combination — an incantation, a rune, and a wand — but some ingredients are duds. Build a list of all combinations, excluding the oddities included below:


```python
incantations = ["abracadabra", "alakazam", "krazaam"] # Not Krazaam
runes = ["wub", "wubwub", "wompwomp"] # Not wompwomp
potential_wands = ['stick', 'branch', 'carrot'] # Not carrot

# Your code that definitely doesn't use `for` here
combinations = []
```

