* [Arguments](#Arguments)
* [Operators are also methods](#operators-are-also-methods)

### Arguments
* Methods with arguments typically use parentheses.
* Methods without arguments typically do not.
* Parentheses are optional in both cases.

```ruby
def welcome(name)
  puts "Welcome, #{name}!"
end
# => :welcome
 
name = 'John'
# => "John"
welcome(name)
# Welcome, John!
# => nil

welcome 'Mary'
# Welcome, Mary!
# => nil
```

### Operators are also methods
```ruby
8 + 2
# => 10
 
8.+(2)
# => 10
```
