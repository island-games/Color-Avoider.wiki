I chose to give tables their own section, since they are probably the hardest to understand concept out of the rest of our variables. Tables are also the key to managing dynamically created object instances.

Tables are essentially the same thing as arrays, which are what they are usually called in other languages, except that the index of a table starts at 1 instead of 0. This may sound a bit confusing, but hopefully once this section is over you will know exactly what I mean.

From the variable section you should already know how to create a table, but you don't really know how to access the information inside of the table.

_Code_

    table1 = {"apple", "orange", "pear", "strawberry"}
    
    -- table1[1] is "apple"
    -- table1[2] is "orange"
    -- table1[3] is "pear"
    -- table1[4] is "strawberry"

The method above is great when you want to access specific elements of an table, but can become tedious if you want to access all elements of the table, especially when your table's size may be in constant fluctuation. For loops are perfect for accessing all elements of an table.

There are two types of for loops you can use to search through an table.

_Code_

    table1 = {"apple", "orange", "pear", "strawberry"}
    
    for i , value in ipairs(table1) do
    
    -- Scans through the table in the order of apple, orange, pear, strawberry
    
    end
    
    for i = #table1, 1, -1 do

    -- Scans through the table in the order of strawberry, pear, orange, apple
    
    end
    
    for i = 1, #table1, 1 do
    
    -- Scans through the table in the order of apple, orange, pear, strawberry
    
    end


