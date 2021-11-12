Functions are procedures that perform actions. It is best to keep your functions limited to one action, so that way it is easier to manage your code and make changes. I prefer to name my functions logically, so I do not have to write too many comments in my code.

Functions are responsible for all game logic, they hold our condition statements, and can even be used to create new game objects. It is important that you have a good grasp on all of the previous categories because things are about to pick up pretty fast from this point.

You write a function by first writing the word function followed up by the function name followed by a set of parenthesis "()". You close your function by writing 'end' below your function.

_Code_

    -- This is a basic function.
    function Function1()
    
    end

The function above does absolutely nothing, its pretty boring. In the example below we will add a value of 1 to our variable.

_Code_

    -- Creates x variable
    x = 0
    
    function AddOneToX()
    -- Adds a value of one to the "x" variable
    x = x + 1
    
    end

Now you see how easy it is to modify our variables through a function, but currently, we are unable to execute the function. Executing our function is pretty simple. You write the name of the function followed by a set of parenthesis.

_Code_

    x = 0
    
    function AddOneToX()
    
    x = x + 1
    
    end
    
    -- Calls function
    AddOneToX()


Pretty simple right? There is one caveat to calling functions in Lua. Lua's code is procedural, meaning that you have to call a function after it has been created in your code. If you fail to do this, you will throw an error in your code, because the function technically does not yet exist in the code. The code below would be considered invalid for this reason.

_Code_

    x = 0
    
    -- This would throw an error
    AddOneToX()
    
    function AddOneToX()
    
    x = x + 1
    
    end

Inside of the parenthesis we can enter something called parameters. Parameters are variables and values that we can pass through to a function, allowing us to make our functions more dynamic, and reusable for multiple situations.

_Note: Variables that are created inside of functions and variables that are created as parameters are local to the function and cannot be accessed outside of the function it was created in._

_Code_

    x = 7
    
    function AddValue(number)
    
    -- Adds the value of the number passed to our x variable
    x = x + number;
    
    end
    
    -- Passes a value of 5 to our function
    AddValue(5)
    
    -- Passes a value of 1 to our function
    AddValue(1)

Well now that you know variables that are created inside functions cannot be used outside of functions, it might make you frustrated if you want to access the variable created in the function. Variables created in functions may not be able to be accessed outside of a function, but we can pass back the value of a variable created in the function with a return statement. Functions can also be ended prematurely with the use of a return statement.

_Code_

    x = 0
    y = 0
    
    function GetNewNumber ()
    -- This function returns a value of 4
    number = 4
    return 4
    end
    
    function CheckValueOfX ()
    --[[
    This function checks if the value of x is equal to 7, and if this is true this function ends. If this is false, we add a value of one to our "x" variable.
    ]]--
    if (x == 7) then
    return;
    end

    x = x +1;
    end
    
    -- "y" will equal the return value, which is 4
    y = GetNewNumber()
    CheckValueOfX()