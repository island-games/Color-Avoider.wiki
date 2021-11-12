There are 5 types of variables I will like to focus on in this tutorial. First are numbers. Numbers are just as simple as they sound, numbers. Despite their simplicity, numbers are the backbone of your game. Numbers can dictate where sprites are located, the current frame of animation, movement speed, and even collision.

_Note: Variables cannot contain spaces. I prefer to write my variables in camelCase. This means the first word is lowercase and while the remaining words will have their first letter capitalized._

_Code_ 

    number1 = 1
    number2 = 1.58
    number3 = .48

The second type of variable is a string. Strings are nothing more than a collection of letters, numbers, and symbols. You can tell tell strings apart from other variable types because they will be encased in double quotes.

_Code_

    string1 = "Hello"
    string2 = "123 ABC"
    string3 = "?><|{}"

The third type of variable is a boolean. Booleans are true and false statements.

_Code_

    statement1 = true
    statement2 = false

The fourth type of variable is the object. Objects are instances of our classes. This may sound a little confusing at the moment, but hopefully you will understand this by the end of the tutorial.

_Code_

    playerObj = Player:New()
    enemyObj = Enemy:New()

The fifth type of variable is the table. I will go over tables more in a later section, but tables are nothing more than a collection of variables. Tables can contain numbers, strings, objects, etc.

_Code_

    table1 = {"string1", "string2", "string3"}
    table2 = {15, 78.659, .39}