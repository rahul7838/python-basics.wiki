I'll explain Python's operators and functional programming tools like filter, map, and reduce with examples:

1. `map()` - Applies a function to every item in an input iterable:
```python
# Syntax: map(function, iterable)

numbers = [1, 2, 3, 4, 5]
# Square each number
squared = map(lambda x: x**2, numbers)
print(list(squared))  # Output: [1, 4, 9, 16, 25]

# Using with multiple iterables
a = [1, 2, 3]
b = [10, 20, 30]
sum_lists = map(lambda x, y: x + y, a, b)
print(list(sum_lists))  # Output: [11, 22, 33]
```

2. `filter()` - Creates an iterator of elements that satisfy a function:
```python
# Syntax: filter(function, iterable)

numbers = [1, 2, 3, 4, 5, 6]
# Get even numbers
even = filter(lambda x: x % 2 == 0, numbers)
print(list(even))  # Output: [2, 4, 6]

# Filter non-empty strings
strings = ['', 'hello', '', 'world', '  ']
non_empty = filter(None, strings)  # None removes empty strings
print(list(non_empty))  # Output: ['hello', 'world', '  ']
```

3. `reduce()` - Applies a function of two arguments cumulatively to the items of a sequence:
```python
from functools import reduce

# Syntax: reduce(function, sequence[, initial])

numbers = [1, 2, 3, 4]
# Calculate product of all numbers
product = reduce(lambda x, y: x * y, numbers)
print(product)  # Output: 24

# With initial value
sum_with_initial = reduce(lambda x, y: x + y, numbers, 10)
print(sum_with_initial)  # Output: 20 (10 + 1 + 2 + 3 + 4)
```

4. Other Common Operators:
```python
# Arithmetic Operators
x = 10
y = 3
print(x + y)    # Addition: 13
print(x - y)    # Subtraction: 7
print(x * y)    # Multiplication: 30
print(x / y)    # Division: 3.333...
print(x // y)   # Floor Division: 3
print(x % y)    # Modulus: 1
print(x ** y)   # Exponentiation: 1000

# Comparison Operators
print(x > y)    # Greater than: True
print(x >= y)   # Greater than or equal to: True
print(x < y)    # Less than: False
print(x <= y)   # Less than or equal to: False
print(x == y)   # Equal to: False
print(x != y)   # Not equal to: True

# Logical Operators
a = True
b = False
print(a and b)  # Logical AND: False
print(a or b)   # Logical OR: True
print(not a)    # Logical NOT: False

# Membership Operators
lst = [1, 2, 3]
print(1 in lst)     # True
print(4 not in lst) # True
```

5. Practical Example Combining Multiple Operators:
```python
from functools import reduce

# Calculate sum of squares of even numbers
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

result = reduce(lambda x, y: x + y,  # Sum
               map(lambda x: x**2,   # Square
                   filter(lambda x: x % 2 == 0, numbers)))  # Filter even

print(result)  # Output: 220 (2² + 4² + 6² + 8² + 10²)
```

6. Using with List Comprehension (Alternative):
```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Same result as above but using list comprehension
result = sum(x**2 for x in numbers if x % 2 == 0)
print(result)  # Output: 220
```

Remember:
- `map()` and `filter()` return iterator objects in Python 3.x
- Use `list()` to convert iterators to lists if needed
- List comprehensions are often more readable than `map()` and `filter()`
- `reduce()` needs to be imported from functools module
- Lambda functions are commonly used with these operators but you can use regular functions too

Would you like me to explain any of these concepts in more detail?