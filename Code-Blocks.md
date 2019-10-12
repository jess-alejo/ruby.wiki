## Code Blocks
* [find](#find)
* [merge](code_blocks/merge)
* [collect](code_blocks/collect)
* [sort](code_blocks/sort)
* [inject](code_blocks/inject)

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