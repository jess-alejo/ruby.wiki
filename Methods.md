* [Arguments](#Arguments)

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


