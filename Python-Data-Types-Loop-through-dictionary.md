### List -- mutable

C = [2, 4, 'john'] # lists can contain different variable types.

### Tuple -- immutable
Tuples are ordered and can have repeat elements.Tuples are faster than lists. If you’re defining a constant set of values and all you’re ever going to do with it is iterate through it, use a tuple instead of a list.

myGroup = ('Rhino', 'Grasshopper', 'Flamingo', 'Bongo')

### Set -- mutable
A set is an unordered collection of items. Every element is unique (no duplicates) and must be immutable (which cannot be changed).

my_set = {1.0, "Hello", (1, 2, 3)}

### Dictionary -- mutable 
Dictionary keys must all be unique.
room_num = {'john': 425, 'tom': 212}

To loop through dictionaries,
  for k, v in room_num.items():
      print(k + ' is in room ' + str(v))