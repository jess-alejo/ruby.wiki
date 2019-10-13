* conditionals
* [loops](#loops)
* [iterators](#iterators)

### loops
* break = terminate the whole loop
* next = jump to the next loop
* redo = redo this loop
* retry = start the whole loop over

### iterators
```ruby
1.upto(5) { puts 'Hello' }
5.downto(1) { puts 'Hello' }
(1..5).each { puts 'Hello' }
```
* integer/floats: times, upto, downto, step
* range: each, step
* string: each_line, each_byte
* array: each, each_index, each_with_index
* hash: each, each_key, each_value, each_pair