# List Comprehensions

Oftentimes, we just need to group a bunch of things together into a list with a small change, and in most programming languages we would just reach for a simple for loop and call it a day:

```python

flavors = [
    'vanilla', 'mint', 'strawberry'
]

my_thoughts_on_ice_cream = []
for flavor in flavors:
    my_thoughts_on_ice_cream.append(f'I like {flavor} ice cream')

print(my_thoughts_on_ice_cream)
# Output: ['I like vanilla ice cream', 'I like mint ice cream', 'I like strawberry ice cream']
```

List comprehensions let us do the same thing in a much more concise way:

```python
flavors = [
    'vanilla', 'mint', 'strawberry'
]   

my_thoughts_on_ice_cream = [f'I like {flavor} ice cream' for flavor in flavors]
```

We can even do conditionals in our statements:

```python
flavors = [
    'vanilla', 'mint', 'strawberry', 'chocolate'
]

my_thoughts_on_ice_cream = []
for flavor in flavors:
    if flavor != 'chocolate':
        my_thoughts_on_ice_cream.append(f'I like {flavor} ice cream')
```

Is the same as:

```python
my_thoughts_on_ice_cream = [f'I like {flavor} ice cream' for flavor in flavors if flavor != 'chocolate']
```

When confronted with more than one way to do things we have to ask ourselves which is best? Plenty of [bikeshedding](https://en.wikipedia.org/wiki/Law_of_triviality) has happened over this very topic, but here are a few things to consider:

1. You are constantly going to make decisions that favor one or some of these things:
    - conciseness,
    - safety,
    - speed,
    - readability,
    - reusability

    Make a conscious decision on what you value in a given codebase and stick to it (don't let the decision just be made for you).
1. Some Python codebases __LOVE__ comprehensions, so you'll need to know this syntax even if you don't care for it.
1. There are some sharp edges to comprehensions — nesting is the big one (more on that next lesson).

List comprehensions (when you're used to them) can communicate intent quickly and concisely.

## Assignment

Boots has dropped a bottle of __for__getfulness and you can no longer use a __for__ loop. Only odd-numbered incantations have magical power, and each must be amplified by 1,000,000. Return a list of all the odd incantations, each multiplied by 1_000_000.


```python
incantations = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55]

# Your code that definitely doesn't use `for` here
odd_incantations = ???
```

