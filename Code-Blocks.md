## Code Blocks
* [find](#find)
* [merge](#merge)
* [collect](#collect)
* [sort](#sort)
* [inject](#inject)

### find
`#find` and `#detect` are synonymous. They return the first object found or nil.

```ruby
# find the first even number
(1..10).find { |i| i % 2 == 0 }
# => 2
(1..10).detect { |i| i % 2 == 0 }
# => 2
```

`#find_all` and `#select` are synonymous. They return an array of object that matches the condition.
```ruby
# find all even numbers
(1..10).find_all { |i| i % 2 == 0 }
# => [2, 4, 6, 8, 10]

(1..10).select { |i| i % 2 == 0 }
# => [2, 4, 6, 8, 10]
```

`#collect` and `#map` are synonymous. They return an array of the result of any processing done upon iterating on an arrays, hashes, or ranges.

```ruby
['apple', 'banana', 'cherry'].map { |fruit| fruit.reverse }
# => ["elppa", "ananab", "yrrehc"]

(1..5).collect { |i| i * 1 }
# => [1, 4, 9, 16, 25]

hash = { a: 111, b: 222, c: 333 }
hash.map { |key, val| key }
# => [:a, :b, :c] # same as hash.keys
```

`#any?` returns a Boolean indicating if a collection has an item or the block condition was met
```ruby
rainbow = %w[red orange yellow green blue indigo violet]
rainbow.any?
# => true
# check if there is a color that has an 'e'
rainbow.any? { |color| color.include? 'e' }
# => true
```

`#all?` returns a Boolean indicating if all the items in a collection met the condition
```ruby
rainbow = %w[red orange yellow green blue purple violet]
# check if all color has an 'e'
rainbow.all? { |color| color.include? 'e' }
# => true
```

`#delete_if?` removes the item in collection that matches the condition
```ruby
rainbow = %w[red orange yellow green blue indigo violet]
# removes all color that has an 'e'
rainbow.delete_if? { |color| color.exclude? 'e' }
# => [indigo]
```

### sort
`#sort` can be used when sorting arrays, ranges and hashes. The spaceship `<=>` operator is used to determine which item should be placed on the left or right of the collection. It always return an array.

```ruby
colors = #w[red green violet yellow]
# sort color by their length of characters
colors.sort { |color1, color2| color1.length <=> color2.length }
# => ["red", "green", "violet", "yellow"]

hash = { b: 222, d: 444, i: 999, g: 777 }
# sort by key
hash.sort { |item1, item2| item1[0] <=> item2[0] }
# sort by value
hash.sort { |item1, item2| item1[1] <=> item2[1] }
```



### merge
`#merge` is used in hashes
```ruby
h1 = { a: 111, b: 222 }
h2 = { b: 333, c: 444 }
h1.merge(h2)
# => { a: 111, b: 333, c: 444 }
```
it's power is more evident when used in code blocks
```ruby
# merge hashes but use only the new value if not nil
h1 = { a: 111, b: 222 }
h2 = { b: nil, c: 444 }
h1.merge(h2) { |key, old_val, new_val| new_val.nil? ? old_val : new_val }
# => { a: 111, b: 222, c: 444 }
```

### inject
`#inject` is often used when accumulating the result of each iteration.

```ruby
array = [*1..10]
# get the total of all numbers in array
array.inject { |memo, number| memo + number }
# => 55

# initialize memo to 10 and add the total of all odd numbers in array
array.inject(10) { |memo, number| number % 2 == 0 ? memo + number : memo }
# => 40

# use inject to find the longest word in an array
fruits = ["apple", "banana", "strawberry", "grapes", "pear"]
fruits.inject { |memo, fruit| memo.length > fruit.length ? memo : fruit }
# => strawberry
```