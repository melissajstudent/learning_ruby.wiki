`all?` 
returns true if and only if each element within the collection resulted in a true return value from the block
  
    deadly_viper_assassination_squad =
    [{ id: 1, name: 'Beatrix' },
    { id: 2, name: 'O-Ren' },
    { id: 3, name: 'Vernita' },
    { id: 4, name: 'Budd', betrays_squad: true }]

    deadly_viper_assassination_squad.all? { |f| f[:name] == 'Quentin' }
    #=> false
    deadly_viper_assassination_squad.all? { |f| f[:id] > 0 }
    #=> true

`any?`
returns true if any of the elements within the collection result in true

    deadly_viper_assassination_squad =
    [{ id: 1, name: 'Beatrix' },
    { id: 2, name: 'O-Ren' },
    { id: 3, name: 'Vernita' },
    { id: 4, name: 'Budd', betrays_squad: true }]

    deadly_viper_assassination_squad.any? { |f| f[:name] == 'Beatrix' }
    #=> true
    deadly_viper_assassination_squad.any? { |f| f[:name] == 'Bill' }
    #=> false

`.each`
Use to iterate over items in an array. It does not alter the collection it iterates. This means that each is useful only for its "side effect", such as printing

`keys`
Takes a hash argument and returns an Array of its keys

`.map`
Creates a new collection based on the action performed on it. It avoids having to create a null array and populating it by iterating over each item.

    def count_by(x, n)
      (1..n).map{|i| i*x}
    end

`.reject`
is called on a collection and returns a new collection of all the elements for which the supplied block returns false.

`.select` 
is called on a collection and returns a new collection of all the elements for which the supplied block returns true.

    deadly_viper_assassination_squad =
    [{ id: 1, name: 'Beatrix' },
    { id: 2, name: 'O-Ren' },
    { id: 3, name: 'Vernita' },
    { id: 4, name: 'Budd', betrays_squad: true }]

    deadly_viper_assassination_squad.select { |f| f[:betrays_squad] }
    #=>[{ id: 4, name: 'Budd', betrays_squad: true }]

`.to_a`
creates a range array

     (1..5).to_a
     #=> [1, 2, 3, 4, 5]

`yield`
returns control to the block with called the method

    def test
    puts "You are in the method"
    yield
    puts "You are again back to the method"
    yield
    end

    test {puts "You are in the block"}
    #=> You are in the method
    #=> You are in the block
    #=> You are again back to the method
    #=> You are in the block

