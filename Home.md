Welcome to the PythonLessons wiki!
```python
students_count = 1000
rating = 4.55
isPublished = False
course_name = """
    Physics
    Chemistry
    Math
"""

age = 20
age = 'Himanshu'

print(students_count, rating, isPublished, course_name)

x = 1
print(id(x))

x = x + 1
print(id(x))

y = [1, 2, 3, 4]
print(id(y))

y.append(5)
print(id(y))

first = "Himanshu"
last = "Kesarvani"
full = F"{first} {last}"
print(full)


guess = 0
answer = 5

while answer != guess:
    guess = int(input("Guess: "))

# Working with function

def increment(number: int, by: int = 1) -> int:
    return (number, number + by)


print(increment(2,3))

# Arguments - xargs

def multiply(*list):
    print(list)
    mul = 1
    for num in list:
        mul *= num
        print(mul)


multiply(1,2,3,4,5)

# Arguments - xxargs

def save_user(**user):
    print(user)
    print(type(user))

save_user(id=1, name="admin")

# Scope
message = "b"
def greet():
    if True:
        message = "a"
        print(message)
    print(message)

greet()
print(message)

# List

numbers = [1, 2, 3, 4, 4, 4, 9]
first, *rest, secondlast, last = numbers

print(first)
print(rest)
print(secondlast)
print(last)

# Looping over list

letters = ["a", "b", "c"]
for index, letter in enumerate(letters):
    print(index, letter)

# Adding and removing items from list

letters = ['a', 'b', 'c']
# Add
letters.append('d')
letters.insert(0, "-")
print(letters)

# Remove
letters.pop()
letters.remove("b")
print(letters)
# del letters[:3]
letters.clear()
print(letters)


# Sorting list

numbers = [3, 51, 2, 8, 6]
# numbers.sort()
print(numbers)

print(sorted(numbers, reverse=True))

#sorting Tuples

items = [
    ("Product1", 10),
    ("Product2", 9),
    ("Product3", 12)
]

def sort_item(item):
    return item[1]

items.sort(key=sort_item, reverse=True)
print(items)

#lambda Expression
items = [
    ("Product1", 10),
    ("Product2", 9),
    ("Product3", 12)
]

items.sort(key=lambda item: item[0], reverse=True)
print(items)

# Map

items = [
    ("Product1", 10),
    ("Product2", 9),
    ("Product3", 12)
]

prices = list(map(lambda item: item[1], items))
print(prices)

#filter

items = [
    ("Product1", 10),
    ("Product2", 9),
    ("Product3", 12)
]


filterPrices = list(filter(lambda item: item[1] > 9, items))
print(filterPrices)

# Comprehension

items = [
    ("Product1", 10),
    ("Product2", 9),
    ("Product3", 12)
]
prices = [item for item in items if item[1] >= 10]
print(prices)

# Zip Function

list1 = [1, 2, 3]
list2 = [10, 20, 30]

print(list(zip(list1, list2)))

# Stack

browsing_session = []
browsing_session.append(1)
browsing_session.append(2)
print(browsing_session)
last = browsing_session.pop()
print(last)
print(browsing_session)
browsing_session[-1]

# Queue FIFO
from collections import deque

queue = deque([])
queue.append(1)
queue.append(2)
queue.append(3)
queue.append(4)
print(queue)
queue.popleft()
print(queue)
queue.pop()
print(queue)

# Tuple
point = 1,
print(type(point))
point2 = (1,2)
print(point2)
point3 = point2 * 3
print(point3)
point4 = point3 + point2
print(point4)
point5 = tuple([1,5])
print(point5)

# Arrays

from array import array

numbers = array("i", [1, 2, 3, 4])
numbers.append(1.0)
print(numbers)

# Sets

numbers = [1, 1, 2, 3, 4, 4, 4, 2]
first = set(numbers)
second = {1, 5}

print(first)
print(first | second)
print(first & second)
print(first - second)
print(first ^ second)

# Dictionaries

point = { "x": 1, "y": 2}
point = dict(x = 1, y = 2)
print(point)
print(point["x"])
print(point["y"])
print(point.get("d", 0))
del point["x"]
print(point)

for key in point:
    print(key)

for key, value in point.items():
    print(key, value)

Dictionary Comprehensions

values = {}
for x in range(5):
    values.append(x * 2)

values = (x * 2 for x in range(5))
print(values)

# Generators
from sys import getsizeof

values = (x * 2 for x in range(100000000))
print("gen: ",getsizeof(values))
values2 = [x * 2 for x in range(100000000)]
print("list: ",getsizeof(values2))
# for x in values:
#     print(x)

# Unpacking Operator

number = [1, 2, 3]
print(*number)
print(1, 2, 3)

values = [*range(5), *"Hello"]
print(values)

first = [1, 2]
second = [3]
values = [*first, "a", *second, *"Hello"]
print(values)

firstD = { "x": 1}
secondD = { "x": 10, "y": 2}
combinded = { **firstD, **secondD, "z": 1}
print(combinded)

# Problems
from pprint import pprint

sentence = "This is a common interview question"

char_frequency = {}

for char in sentence:
    if char in char_frequency:
        char_frequency[char] += 1
    else:
        char_frequency[char] = 1

# pprint(char_frequency, width=1)
char_frequency_sorted = sorted(
    char_frequency.items(), key=lambda kv: kv[1], reverse=True)

print(char_frequency_sorted[0])


# Exception

numbers= [1, 2] 
print(numbers[3])

try:
    with open('test.py') as file: # not required finally keyword
        print("File Opened.")
    age = int(input("Age: "))
    xfactor = 10/age
except ValueError:
    print("You didn't enter a valid age.")
except ZeroDivisionError:
    print("Your age should be greater than 0")
else:
    print("No exception were thrown")
# finally:
#     file.close()

print("Execution Continues")

# Raising Exception

from timeit import timeit

code1 = """
def calclulate_xfactor(age):
    if age <= 0:
        raise ValueError("Age cannot be 0 or less")
    return 10 / age
try:
    calclulate_xfactor(-1)
except ValueError as error:
    pass
"""

print("first code", timeit(code1, number=10000))


code2 = """
def calclulate_xfactor(age):
    if age <= 0:
        return None
    return 10 / age
xfactor =    calclulate_xfactor(-1)
if xfactor == None:
    pass
"""
print("second code", timeit(code2, number=10000))


######################################################

# Clases - Is a blueprint to create new objects
# Object: Instance of a class

# Class: Human
# Objects: John, Mary, Jack

class Point:
    default_color = 'red'
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def draw(self):
        print(f"Point ({self.x}, {self.y})")

    @classmethod
    def zero(cls):
        return cls(0,0)

Point.default_color = "Yellow"

# point = Point(1, 2)
point = Point.zero()
point.default_color = "Blue"
point.draw()
print(point.default_color)
print(Point.default_color)

another = Point(3,4)
another.default_color = "Green"
print(another.default_color)
another.draw()

Magical Functions
```