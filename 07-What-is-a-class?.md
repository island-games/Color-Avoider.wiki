Classes are the files that will hold the variables and functions of your objects. Lua does not have a built in class system, so I will teach you how to build classes, which will make it easier to manage all of our game objects. Our classes do not have represent visual game objects on the screen, they can also hold abstract information that the player may never see, such as game rules or other behind the scenes mechanics. Our Index class is actually one of those abstract classes. The Index class itself is not a physical game object on screen, but instead starts and updates our game.

The first thing you need to do to add a class to your game is including it in your index class. We do this with the require function. I like to add these functions to the top of my index file.

_Code_

    -- We do not add the Lua extension to the function.
    -- I like to keep all of my script files, except for my index file in a script folder.
    require("app0:/scripts/Class")

The code below is an example on how to build a basic class.

_Code_

    -- Sets the table for the class
    Class = {}
    
    -- This function creates an instance of this class
    function Class:New()
    -- These 3 lines below set the instance of the actual class.
    class = {}
    setmetatable(class, self)
    self.__index = self
    
    -- You create variables for the instance of the variable by writing the name of the instance followed by a period and the variable name.
    class.variable1 = 4
    class.variable2 = "hello"
    
    -- We usually want to  attach our instances to a table in your index, so we use a return function to attach this instance to that variable.
    return class
    end

This next part may be a bit confusing since I am not the best person to explain things so I hope I can explain this is a half decent way. Our variables and functions in our classes can be global or local. Global means the function or variable can be accessed from any from any class. Local means that the function or variable can only be directly accessed inside its in own class. There is also a way to access locally stored variables and call local functions from outside of classes, and we will be covering all of that right now.

This is our index class, and starting point of our program.

_Code_

    class1Table = {}
    
    function CreateClass1()
    -- Creates an instance of the Class1 object
    table.insert(class1Table,#class1Table + 1,Class1:New())
    
    end
    
    CreateClass1()
    
    while (true) do
    
    for i, value in ipairs(class1Table) do
    // Executes the Update function of each Class1 instance
    class1Table[i]:Update()
    
    end
    
    end

This is the external class that we will be accessing.

_Code_

    -- This variable is global, and can be easily accessed outside of the class.
    -- This table contains the actual class. The name of the .lua file should match the name of this table.
    Class1 = {}
    
    -- All functions in the class should start with name of the classes table followed by a colon(:) and then the name of the function
    function Class1:New()
    -- This table will hold all of the variables for the instance of the class
    class1 = {}
    setmetatable(class1, self)
    self.__index = self
    
    -- This variable is local
    -- Adding the table name followed by a period before a variable will make that variable local to class
    class1.variable1 = 1
    
    end
    
    
    function Class1:Count()
    -- Self is used as a prefix to reference a variable of an instance
    self.variable1 = self.variable1 + 1
    end
    
    function Class1:Update()
    -- Self is used as prefix to reference a function of an instance
    self:Count()
    end