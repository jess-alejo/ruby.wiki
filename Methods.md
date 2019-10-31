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
# Mathematical operators
# 8 + 2
8.+(2)
# => 10

# 5 * 5
5.*(5)
# => 25
```

```ruby
# array
fruits = %w[apple banana]
# => ["apple", "banana"]

# fruits << 'cherry'
fruits.<<('cherry')
# => ["apple", "banana", "cherry"]

# fruits[2]
fruits.[](2)
# => "cherry"

# fruits[3]= 'dates'
fruits.[]=(3, 'dates')
=> "dates"

fruits
# => ["apple", "banana", "cherry", "dates"]
```
Syntactic sugar is syntax within a programming language that is designed to make things easier to read or to express.

### Conventions
`.` indicates a class method (`.colors`) while `#` indicates an instance method (`#full_name`)

```ruby
class Car
  attr_accessor :make, :year, :color
  attr_reader :wheels
  attr_writer :doors

  def initialize(options = {})
    self.make = options[:make] || 'Volvo'
    self.year = (options[:year] || 2007).to_i
    self.color = options[:color] || 'unknown'
    @wheels = 4
  end

  def self.colors
    %w[blue black red green]
  end

  def full_name
    "#{year} #{make} (#{color})"
  end
end
```


