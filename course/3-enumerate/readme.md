# Enumerate

> [!lane] Hey Zach, will you grab me a #2?

Back at the ice cream shop. The menu board needs numbers, customers are calling out their "waffle, half whip, vanilla, with brownie bit" orders and having some "precooked" numbered options is just the thing.

The instinct most folks reach for first is a manual counter:

```python
flavors = ['vanilla', 'mint', 'strawberry']

i = 1
for flavor in flavors:
    print(f'{i}. {flavor}')
    i += 1

# 1. vanilla
# 2. mint
# 3. strawberry
```

This is good, but it's such a common pattern that Python has a built-in for it. [`Enumerate`](https://docs.python.org/3/library/functions.html#enumerate) hands you both the index and the item on each pass, no counter needed:

```python
flavors = ['vanilla', 'mint', 'strawberry']

for i, flavor in enumerate(flavors):
    print(f'{i + 1}. {flavor}')  # enumerate starts at 0, so we add 1

# 1. vanilla
# 2. mint
# 3. strawberry
```


> [!zach] `enumerate(flavors, start=1)` also exists if you want to initialize the counter at a different number, though I'm not sure I've ever seen it in the wild.

## Assignment

The shop is printing its menu. **Complete the `format_menu` function**. It accepts a list of flavor strings and returns a numbered list of strings like `"1. vanilla"`, `"2. mint"`, and so on.

- Use `enumerate` and `i + 1` for 1-based numbering
- Flavors are already lowercase

```python
cones = ['sugar cone', 'chocolate cone', 'vanilla cone']
flavors = ['vanilla', 'mint', 'strawberry']

# Your code here that uses `enumerate`

```
