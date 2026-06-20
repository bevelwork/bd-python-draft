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

Okay that's pretty straightforward if a bit nested, can we use a comprehension here?

```python
menu = [f'{flavor} {cone} with {topping}' for cone in cones for flavor in flavors for topping in toppings]
```

Well thats a bit longer, but its nice and concise, and avoids some whitespace nesting, but what if we go deeper?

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
        for topping in toppings:
            if topping == 'top hat':
                continue
            menu.append(f'{flavor} {cone} with {topping}')
```

What would the the list comprehension look like here?

```python
menu = [f'{flavor} {cone} with {topping}' for cone in cones for flavor in flavors for topping in toppings if cone != 'traffic' and flavor != 'chocolate' and topping != 'top hat']
```

You can see where this might get a bit cumbersome. Different folks draw the line to different places. But to my taste I like comprehensions for "one level" of work/decision, and grab a traditional loop.

> [!zach] I often am working on teams of folks that have various different backgrouns and specifically experience in writing `python`. Ergo I try not to use python-isms to the extreme you might otherwise as the plain loop primitives are pretty much always familiar regardless of background.

## Assignment

The bottle of __for__getfulness is beginning to wear off, but you are under its effects for a while longer. Return a list of all the odd incantations, each multiplied by 1_000_000, if the number is divisbile by 3 add the word "wub", and if its divisible by 7 add "wubwub".


```python
incantations = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55]

# Your code that definitely doesn't use `for` here
odd_incantations = ???
```
