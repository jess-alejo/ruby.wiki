Welcome to the ruby wiki!

## Code Blocks
* [find](#find)
* [merge](code_blocks/merge)
* [collect](code_blocks/collect)
* [sort](code_blocks/sort)
* [inject](code_blocks/inject)

## Code Blocks
### find
The methods `#find` and `#detect` are synonymous

```ruby
# find the first even number
(1..10).find { |i| i % 2 == 0 }

(1..10).detect { |i| i % 2 == 0 }
```

The methods `#find_all` and `#select` are synonymous
```ruby
# find all even numbers
(1..10).find_all { |i| i % 2 == 0 }

(1..10).select { |i| i % 2 == 0 }
```

### merge
`#merge` is used in hashes
```ruby
h1 = { a: 111, b: 222 }
h2 = { b: 333, c: 444 }
h1.merge(h2)
```
it's power is more evident when used in code blocks
```ruby
# merge hashes but use only the highest value
h1 = { a: 111, b: 222 }
h2 = { b: 333, c: 444 }
h1.merge(h2) { |key, old, new| old > new ? old : new }
```