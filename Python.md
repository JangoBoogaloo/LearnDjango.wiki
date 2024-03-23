## Data Structure

### List
* Can have different datatype
* Can even have list type as an element

Print List
```Python
list1 = [1,2,3,4,5]
print(*list1)
print(list1, sep = " ")
list1.insert(index, data)
list1.append(data)
list1.extend(list2)
list1.pop(index) #remove and return at index
del list1[2] #delete item at index 2

for x in list1:
    print(x)
```


### Tuple
```Python
my_tuple = (1, "strings", 4, 5, 4, True)
print(type(my_tuple))
print(my_tuple.count(True))
print(my_tuple.count(4))
```
**Tuple is Immutable**
```Python
my_tuple[2] = 3 # this is wrong and throw error
```

### Set
* Can not have duplicate. It will ignore duplicate elements
```Python
set1 = {1, 2, 3, 4, 5, 1}
set2 = {4, 5, 6, 7, 8}
print(set1)  # 1,2,3,4,5
print(set1 | set2) #1, 2, 3, 4, 5, 6, 7, 8
print(set1 & set2) #4, 5
print(set1 - set2) #1, 2, 3
print(set1 ^ set2) #1, 2, 3, 6, 7, 8
```

### Dictionary
```Python
sample_dict = {1: "coffee", 3: "milk"}
sample_dict[2] = "tea"
del sample_dict[1]
print(type(sample_dict))
print(sample_dict)

for key, val in sample_dict.items():
    print(f"{key}: {val}")

set1 = set()
print(type(set1))
```

### args and kwargs
* args: **non-keyword arguments**
```Python
def sum(*args):
    sum = 0
    for x in args:
        sum += x
    return sum
print(sum(1,2,3,4,5))
```

* kwargs: **keyword arguments**
```Python
def sum(**kwargs):
    sum = 0
    for k,v in kwargs.items():
        sum += v
    return sum
print(sum(a=1,b=2,c=3,d=4,e=5))
```

## Function

### [Slice](https://docs.python.org/3/library/functions.html#slice)

```Python
# [start: stop: step]
txt = "abcdefg"
reverse_txt = txt[::-1]
print(reverse_txt)

```

### [Map](https://docs.python.org/3/library/functions.html#map)

```Python
datalist = [1, 2, 3, 4, 5]

def increase_one(data):
    return data + 1

newData = list(map(increase_one, datalist))

print(newData)

```

### [Filter](https://docs.python.org/3/library/functions.html#filter)
**If function is None, the identity function is assumed, that is, all elements of iterable that are false are removed.**
```Python
datalist = [-1, 2, -3, 4, -5]

def positive(data):
    if data > 0:
       return data

newData = list(filter(positive, datalist))

print(newData)
```

## OOP

### [Abstract Base Classes](https://docs.python.org/3/library/abc.html)

## Scope LEGB

### Local

### Enclosed

### Global

### Built-in