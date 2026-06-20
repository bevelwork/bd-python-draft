Oftentimes, we just need to group a bunch of things together into a list with a small change, and in most programming languages we would just reach for a simple for loop and call it a day:

```python

flavors = [
    'vanilla', 'mint', 'strawberry'
]

my_thoughts_on_icecream = []
for flavor in flavors:
    my_thoughts_on_icecream.append(f'I like {flavor} ice cream')

print(my_thoughts_on_icecream)
# Output: ['I like vanilla ice cream', 'I like mint ice cream', 'I like strawberry ice cream']
```

List comprehensions let us do the same thing in a much more concise way:

```python
flavors = [
    'vanilla', 'mint', 'strawberry'
]   

my_thoughts_on_icecream = [f'I like {flavor} ice cream' for flavor in flavors]
```

We can even do conditionals in our statments:

```python
flavors = [
    'vanilla', 'mint', 'strawberry', 'chocolate'
]

my_thoughts_on_icecream = []
for flavor in flavors:
    if flavor != 'chocolate':
        my_thoughts_on_icecream.append(f'I like {flavor} ice cream')

## Is the same as:

my_thoughts_on_icecream = [f'I like {flavor} ice cream' for flavor in flavors if flavor != 'chocolate']
```

So when confronted with `>1` way to do things we have to ask ourselves which is best? And many a [bike has been shed](https://en.wikipedia.org/wiki/Law_of_triviality) over this very topic.

So here are a few things to consider:

1. You are constantly going to make decisions that favor conciseness, safety, speed, readibility, and "reuseability" are you're writing code. Make a conscious decision on what you value in a given code base and stick to it (don't let the decision just be made for you).
1. Some python codebases __LOVE__ comprehensions, so you'll need to know this syntax even if you don't care for it.
1. There are some sharp edges to comprehensions, so know when you should skip them.

## Assignment

Boots has dropped a bottle of __for__getfulness and you can no longer use a for loop. Yet we need a list of all the odd numbers in this list multiplied by 1_000_000.


```python
odd_numbers = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29, 31, 33, 35, 37, 39, 41, 43, 45, 47, 49, 51, 53, 55, 57, 59, 61, 63, 65, 67, 69, 71, 73, 75, 77, 79, 81, 83, 85, 87, 89, 91, 93, 95, 97, 99]

# Your code here
```

