Condition statements are the logic of our code. The most basic condition statement is an if statement. If statements are declared by writing the word "if" followed by a set of parenthesis (inside the set of parenthesis will be the statement we are checking to be true), followed by the word then. We close the if statement with the word end. Between the "then" and the "end" is the code the Lua interpreter will execute if our condition statement is met.

_Code_

    if (this is true) then
    -- the code in this condition statement will be executed if the above statement is true
    end
    
    -- Operator "==" checks if the variables on both sides of the equation are equal to each other.
    -- Operator ">" checks if the variable on the left is greater than the variable on the right.
    -- Operator "<" checks if the variable on the left is less than the variable on the right.
    -- Operator ">=" checks if the variable on the left is greater or equal to the variable on the right.
    -- Operator "<=" checks if the variable on the left is less than or equal to the variable on the right.
    
    if (variable1 == 5) then
    
    variable1 = 0;
    end

We can also link together multiple if statements. Once a condition is met, it will execute the code in that specific condition, and then end the if statement. We can also attach an else at the end of our else and elseif statements, which will execute if none of the previous conditions are met.

_Code_

    if (x == 12) then
    -- execute this code
    
    elseif (x == 75) then
    -- execute this code
    
    else
    -- execute this code
    
    end

For loops allow us to repeat the code inside of a condition statement until the condition set in the loop is true. You write a for loop by first writing the word for, then you declare a variable for your for loop, you then insert a comma to separate the next portion. After the variable declaration comes the condition you are comparing to, you then insert another comma, the last portion of the for loop is the action that will be taken if the condition has not been met. This is then followed by the word "do", and the loop is closed by the word "end".

_Note: You can end a loop prematurely with the word "break"._

_Code_

    -- In the loop below i is are variable we have declared and it starts with the value of 0.
    -- The second part of the loop checks if the value of our declared variable is equal to 10. If the condition is not met it will then execute the code inside of the loop.
    -- The last portion then adds a value of one to our "i" variable.
    -- This process will repeat until the condition is met.
    
    for i = 0, 10, 1 do
    
    end 

    
    -- This function does the same as above, but instead of adding one to our "i" variable, it subtracts one.
    for i = 10, 0, -1 do
    
    end


While loops are similar to for loops, but has one major difference, the code inside the statement executes until the condition inside is no longer true. A single while statement will essentially act as the engine executor to our game.

_Code_

    -- This loop will continue until our variable is no longer equal to four.
    while (variable1  ==  4) do
    
    
    end