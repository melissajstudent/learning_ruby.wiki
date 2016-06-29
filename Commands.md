`chomp`
chomp removes any trailing whitespace from the string gets returns

`def`  
define a method

`else`
shortcut

    def greet(name)
      if name == "Johnny"
        return "Hello, my love!"
      else 
        return "Hello, #{name}!"
      end
    end

    name == 'Johnny' ? "Hello, my love!" : "Hello, #{name}!"

`elsif`
else if. Note, there is no second 'e' in else.

`p`
use in the same manner as puts when there are values that we don't want to convert to strings; p prints the true value of an object, rather than a string-ified version of the object

`prints`
works just like puts but does not insert a new line

`puts`
converts a value to a string and then prints it.

`unless`
opposite of if. Use it in simple cases where it makes the conditional easier to read.

`+=`
reassign variables that already have values. For example, instead of writing x = x + 5 you can use the += operator: x += 5

`#`
comment

`#=>`
denotes what the line above should return

`<<`
add element to end of the array

`%w`

    %w{10 20 #{10+20}}
    #=> ["10", "20", "\#{10+20}"]


`%W`

    %W{10 20 #{10+20}}
    #=> ["10", "20", "30"]