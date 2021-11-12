Now that you have went through all of the tutorials, we will make a small game that will take advantage of what we learned. The game will be a small avoider game, where the player must change the color of their character to avoid the incoming objects. I will not go line by line breaking down this code, but instead just post the code samples of each class and explain the purpose of each function. From what you have learned previously, you should be able to decipher the code.

The first class that I am going to focus on is our 'Index' Class. The Index class is the starting point of our program, and will be responsible for updating our game loop, and drawing our sprites.

The StartGame Function does exactly what it says, it starts the game. It adds the Game Controller, Player, Controller Listener, and Score Display objects to the our game. The UpdateGame Function is responsible for updating all of our game logic. The Draw Function is responsible for drawing all of the sprites on screen. The while loop at the bottom of the class is our actual game loop. The first function call is our Input Listener (since input detection should be done first), next is our Draw function, and inside of an if statement is our UpdateGame Function.

_Code_

    -- Loads all Lua files that required to play our game
    require("app0:/scripts/Player")
    require("app0:/scripts/Enemy")
    require("app0:/scripts/Controller")
    require("app0:/scripts/GameController")
    require("app0:/scripts/Score")
    require("app0:/scripts/Pause")
    require("app0:/scripts/GameOver")
    
    -- Sets the CPU speed of our game to the max clock speed
    System.setCpuSpeed(444) 
    
    -- initializes our sound engine
    Sound.init() 
    -- loads our song
    song = Sound.openMp3("app0:/CityLights.mp3")
    -- plays the song and loops it forever
    Sound.play(song,LOOP) 
    
    -- Loads our font
    TextFont = Font.load("app0:/Fonts/6809chargen.ttf")
    
    -- A list of tables, each one will hold specific game objects
    playerObj = {}
    enemyObj = {}
    pauseObj = {}
    gameOverObj = {}
    gameControllerObj = {}
    controllerObj = {}
    scoreObj = {}
    
    -- Our timer which will control our framerate
    timerObj = Timer.new()
    
    
    
        
    function StartGame()
      -- Creates our controller, player, game controller, and score game objects and adds each to their table
      table.insert(controllerObj,#controllerObj + 1,Controller:New())
      table.insert(playerObj,#playerObj + 1,Player:New(450,300))
      table.insert(gameControllerObj, #gameControllerObj + 1, GameController:New())
      table.insert(scoreObj, #scoreObj + 1, Score:New())
    end
    
    
    function UpdateGame()
      --Updates for all game logic
      for i, value in ipairs(pauseObj) do
      isDead = pauseObj[i]:Update()
      
      -- Checks if our pause screen should close
      if(isDead == true) then
        -- Removes the pause screen
      table.remove(pauseObj,i)  
    
      end
      
        return
      end
      
      
      for i, value in ipairs(gameOverObj) do
        isDead = gameOverObj[i]:Update()  
        
        if(isDead == true) then
          
        table.remove(gameOverObj, i)  
        
         for y, value in ipairs(gameControllerObj) do
         gameControllerObj[y]:ResetGame()  
         end
         
        end
            
        return
      end
      
      
       for i, value in ipairs(playerObj) do
         -- The Update for all player objects
        playerObj[i]:Update()
      end
      
      for i = #enemyObj, 1, -1 do
        -- Update for all enemy objects, it also returns the alive state of the object. If the returned value is true, it removes the object.
       isDead = enemyObj[i]:Update()
       if(isDead == true) then
         for y, value in ipairs(gameControllerObj) do
            gameControllerObj[y]:AddToScore()
           end
          table.remove(enemyObj, i)
       end
      end
      
       for i, value in ipairs(gameControllerObj) do
         -- Updates our game logic controller.
        gameControllerObj[i]:Update()
      end
      
      
      
      for i, value in ipairs(controllerObj) do
        -- Gets the "was the button was pressed on the current frame" boolean value
        controllerObj[i]:GetCanPresses()
      end
    end
    
      -- Draws all of the objects on screen.
    function Draw()  
      --  Starts the drawing process. This function must be called to draw anything to the screen
      Graphics.initBlend() 
      
      -- Clears the screen of anything drawn from the last cycle.
      Screen.clear()
       
       -- Draws the player
      for i, value in ipairs(playerObj) do
        playerObj[i]:Draw()
      end
      
      -- Draws the enemies
      for i, value in ipairs(enemyObj) do
        enemyObj[i]:Draw()
      end
      
      -- Draws the score keeping object
      for i, value in ipairs(scoreObj) do
        scoreObj[i]:Draw()
      end
      
      
      -- Draws the pause screen
      for i, value in ipairs(pauseObj) do
        pauseObj[i]:Draw()
      end
      
      -- Draws the gameover screen
      for i, value in ipairs(gameOverObj) do
        gameOverObj[i]:Draw()  
      end
      
    
      Screen.flip()
      -- Ends the draw the process for the current cycle
      Graphics.termBlend()
      
    end
    StartGame()
    
    while(true) do
      for i, value in ipairs(controllerObj) do
        -- Gets button presses and releases
        controllerObj[i]:GetButtonPresses()
      end
      
      Draw()
      -- Checks if enough time has passed to update game logic
      if(Timer.getTime(timerObj) >= 16.7) then
          -- Resets the logic timer
        Timer.reset(timerObj)
        
        -- Executes the game logic update loop
        UpdateGame()
      
      end
      
    end

The next class I am going to focus on is our Controller class. This class is responsible for handling all button inputs. The class can be reused for most projects. The GetButton function checks for button presses. We use the built in Controller read function of LPP. Its pretty straight forward, if a button is pressed we turn the boolean to true, if its not pressed we set the boolean to false.

The CanGetPresses function checks for the "first frame press" of the button. It checks if a button press is true, if the press is true, then we set the "canBePressed" to false, if not then they are set to true. As you may notice, there is no Update function in this class, this is because we run the GetButton function in the beginning of each update cycle, and the CanGetPresses function at the end of of each frame.

_Code_

	Controller = {}

	function Controller:New()
	  controller = {}
	  setmetatable(controller, self)
	  self.__index = self

	  controller.leftIsPressed = false
	  controller.rightIsPressed = false
	  controller.upIsPressed = false
	  controller.downIsPressed = false
	  controller.squareIsPressed = false
	  controller.triangleIsPressed = false
	  controller.circleIsPressed = false
	  controller.crossIsPressed = false
	  controller.startIsPressed = false

	  controller.squareCanBePressed = false
	  controller.crossCanBePressed = false
	  controller.circleCanBePressed = false
	  controller.triangleCanBePressed = false
	  controller.startCanBePressed = false

	  return controller
	end

	function Controller:GetButtonPresses()

	  -- Check if buttons are pressed if they are then it sets the boolean to true, if buttons are released it sets the boolean to false

	  if(Controls.check(Controls.read(),SCE_CTRL_UP)) then
		self.upIsPressed = true
	  else
		self.upIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_DOWN)) then
		self.downIsPressed = true
	  else
		self.downIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_LEFT)) then
		self.leftIsPressed = true
	  else
		self.leftIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_RIGHT)) then
		self.rightIsPressed = true
	  else
		self.rightIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_CROSS)) then
		self.crossIsPressed = true
	  else
		self.crossIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_TRIANGLE)) then
		self.triangleIsPressed = true
	  else
		self.triangleIsPressed = false
	  end

	  if(Controls.check(Controls.read(),SCE_CTRL_SQUARE)) then
		self.squareIsPressed = true
	  else
		self.squareIsPressed = false
	  end
	  if(Controls.check(Controls.read(),SCE_CTRL_CIRCLE)) then
		self.circleIsPressed = true
	  else
		self.circleIsPressed = false
	  end  

	  if(Controls.check(Controls.read(),SCE_CTRL_START)) then
		self.startIsPressed = true
	  else
		self.startIsPressed = false
	  end  

	end

	function Controller:GetCanPresses()

	  -- The can be pressed ensures that an action is only done once per button press, instead of each frame the button is pressed.
	  -- In some cases you will want an action to be executed each frame of a button press such as in movement, which is why we are not checking for those button presses.

	  if(self.squareIsPressed == false) then
		self.squareCanBePressed = true
	  else
		self.squareCanBePressed = false
	  end

	  if(self.crossIsPressed == false) then
		self.crossCanBePressed = true
	  else
		self.crossCanBePressed = false
	  end

	  if(self.circleIsPressed == false) then
		self.circleCanBePressed = true
	  else
		self.circleCanBePressed = false
	  end

	  if(self.triangleIsPressed == false) then
		self.triangleCanBePressed = true
	  else
		self.triangleCanBePressed = false
	  end


	  if(self.startIsPressed == false) then
		self.startCanBePressed = true
	  else
		self.startCanBePressed = false
	  end


	end

The next class we are focusing on is our Player class. The our Player class has to do a few functions. Beside our Draw and Update functions, our player must be able to move, change colors, pause the game, and detect collisions.

The Move function of this class is pretty straight forward. We check if our pad booleans are true, if they are the player will move accordingly. I have used 4 individual if statements instead of one long elseif statement so our player can move diagonally as well. This could also be done by creating 2 separate conditional statements, once involving vertical movement, and another for horizontal. After those 4 if statements, we have 4 more if statements that keeps our player sprite in bounds. We use 4 if statements, instead of 1 elseif statement, since it may be possible that our player can be out of bounds on the x and y axis at the same time. This could also be achieved in 2 separate conditional statements using if and else if for both vertical and horizontal checks.

The ChangeColor function checks the button presses of our Controller class. If the isPressed and canBePressed boolean of the pressed button both equals true we change the string name. This will then change the color of the player when the Draw function is called.

The CheckPlayerCollision checks our players collision against the enemies. We create a loop that cycles through each enemy on screen. Inside of that loop is a function that returns the values of our enemies collision points and color through our enemies GetDimensions function (I will go over this function in the enemy section). We then take those values and compare it against our collision points and colors. If the colors do not match and contact is made, we kill the player and show the game over screen.

The PauseGame function first checks if a pause screen is currently in existed, if this is true it returns the function, and if false it creates a new pause screen.

_Code_

	Player = {}
	PlayerSpriteSheet =  Graphics.loadImage("app0:/Sprites/Player.png")

	function Player:New(xPos,yPos)
	  player = {}
	  setmetatable(player, self)
	  self.__index = self

	  player.x = xPos
	  player.y = yPos
	  player.isAlive = true
	  player.currentColor = "red"
	  return player
	end

	function Player:Move()
	  -- Gets the list of controller objects
	  for i, value in ipairs(controllerObj) do
		-- Checks if dpad buttons are pressed, if any are pressed it will change our x or y variable.
		if(controllerObj[i].upIsPressed == true) then
		  self.y = self.y -4
		end

		if(controllerObj[i].leftIsPressed == true) then
		  self.x = self.x - 4
		end

		if(controllerObj[i].rightIsPressed == true) then
		  self.x = self.x + 4
		end

		if(controllerObj[i].downIsPressed == true) then
		  self.y = self.y + 4
		end
		-- Check if player is off the screen to the left, if true keeps the player in bounds
		if(self.x < 0) then
		  self.x = 0  
		end

		-- Check if the player if off the screen on the right, if true keeps the player in bounds
		if(self.x > 928) then

		  self.x = 928
		end


		-- Check if the player is off the screen on the top, if true keeps the player in bounds
		if(self.y < 0) then
		  self.y = 0  
		end

		-- Check if the player is off the screen on the bottom, if true keeps player in bounds
		if(self.y > 512) then

		  self.y = 512  
		end


	  end

	end

	function Player:ChangeColor()

	  -- Changes the color of the player based off the button presses
	  for i, value in ipairs(controllerObj) do

		-- If triangle is pressed the player will turn red
		if(controllerObj[i].triangleIsPressed == true and controllerObj[i].triangleCanBePressed == true) then
		  self.currentColor = "red"
		end

		-- If circle is pressed the player will turn yellow
		if(controllerObj[i].circleIsPressed == true and controllerObj[i].circleCanBePressed == true) then
		  self.currentColor = "yellow"
		end

		-- If cross is pressed the player will turn green
		if(controllerObj[i].crossIsPressed == true and controllerObj[i].crossCanBePressed == true) then
		  self.currentColor = "green"
		end

		-- If square is pressed the player will turn blue
		if(controllerObj[i].squareIsPressed == true and controllerObj[i].squareCanBePressed == true) then
		  self.currentColor = "blue"
		end


	  end
	end


	function Player:CheckCollision()
	  for i = #enemyObj, 1, -1 do

		-- Gets the dimension and color of the current enemy object and adds them to the table in this order left, right, top, bottom, and color
		self.dimensions =  enemyObj[i]:GetDimensions()
		-- compares the player right side to the enemies left side and then compares the players left side to the enemies right.
		if(self.x + 32 > self.dimensions[1] and self.x < self.dimensions[2]) then

		  -- compares the players bottom side to the enemies top side and compares the players top side to the enemies bottom side
		  if(self.y + 32 > self.dimensions[3] and self.y < self.dimensions[4]) then

			-- Compares the players current color to the color of the enemy, if the colors dont match it executes code
			if(self.currentColor ~= self.dimensions[5]) then

			  for i, value in ipairs(gameControllerObj) do
				-- Ends the game
				gameControllerObj[i]:GameOverScreen()

			  end
			  -- breaks from the enemy do for statement, without this break it will throw can throw an error looking for objects that no longer exist.
			  break
			end

		  end


		end


	  end

	end

	function Player:Draw()

	  -- Checks the color of the player, and if the color of the player is equal to the value we are checking then it will the selected frame from the sprite sheet.

	  if(self.currentColor == "red") then
		Graphics.drawImageExtended(self.x, self.y, 0, 0, 32, 32, 1, 1, PlayerSpriteSheet)
	  end

	  if(self.currentColor == "yellow") then
		Graphics.drawImageExtended(self.x, self.y, 31, 0, 32, 32, 1, 1, PlayerSpriteSheet)
	  end

	  if(self.currentColor == "green") then
		Graphics.drawImageExtended(self.x, self.y, 0, 31, 32, 32, 1, 1, PlayerSpriteSheet)
	  end

	  if(self.currentColor == "blue") then
		Graphics.drawImageExtended(self.x, self.y, 31, 31, 32, 32, 1, 1, PlayerSpriteSheet)
	  end


	end



	function Player:PauseGame()
	  -- Checks if a Pause screen already exist
	  if(#pauseObj > 0) then
		return  
	  end


	  for i, value in ipairs(controllerObj) do

		-- Checks if the start button has been pressed
		if(controllerObj[i].startIsPressed == true and controllerObj[i].startCanBePressed == true) then
		  -- Creates the pause screen
		  table.insert(pauseObj, #pauseObj + 1, Pause:New())

		end

	  end

	end


	function Player:Update()
	  -- Players update function
	  self:ChangeColor()
	  self:Move()
	  self:CheckCollision()
	  self:PauseGame()
	end

The New function of the enemy class creates our enemies, we use a few parameters to set the position, color, and dimensions of our enemy.

The Draw function in our enemy class is a bit interesting for 2 reasons. First we use an if function to decide the color of our enemy, and second we use LPP built in rectangle function to draw our enemy.

The Move function is your first taste of AI (not really but play along), based off of our enemies given direction, it will move 10 pixels in that direction. Directions are assigned when objects are created.

The CheckDeathPosition checks if our enemy is out of bounds, and if any of those if statements are true it will mark it as dead.

The GetDimensions function should be a little familiar. We called this function in our player class, but I did not really give an explanation for the function. I will break it down here. We start by creating a table, which will hold the values of the enemies boundary, and color. We then return this value (which is what was passed to our player class).

_Code_

	Enemy = {}

	function Enemy:New(xPos,yPos,widths,heights,directions,colors)
	  enemy = {}
	  setmetatable (enemy, self)
	  self.__index = self

	  enemy.color = colors
	  enemy.x = xPos
	  enemy.y = yPos
	  enemy.width = widths
	  enemy.height = heights
	  enemy.direction = directions
	  enemy.isDead = false
	  return enemy
	end

	function Enemy:Draw()
	  -- Enemies are drawn using LPP rectangle function instead of using a sprite sheet

	  -- Checks if the color type is red
	  if(self.color == "red") then
		-- Draws a red enemy
		self.sprite =  Graphics.fillRect(self.x, self.x + self.width, self.y, self.height + self.y, Color.new(255,0,0)) 
	  end


	  -- Checks if the color type is yellow
	  if(self.color == "yellow") then
		-- Draws a yellow enemy
		self.sprite =  Graphics.fillRect(self.x, self.x + self.width, self.y, self.height + self.y, Color.new(255,255,0)) 
	  end


	  -- Checks if the color type is green
	  if(self.color == "green") then
		-- Draws a green enemy
		self.sprite =   Graphics.fillRect(self.x, self.x + self.width, self.y, self.height + self.y, Color.new(0,255,0)) 
	  end


	  -- Checks if the color type is blue
	  if(self.color == "blue") then
		-- Draws a blue enemy
		self.sprite =  Graphics.fillRect(self.x, self.x + self.width, self.y, self.height + self.y, Color.new(0,0,255)) 
	  end


	end

	function Enemy:Move()
	  -- Moves the enemies based on their direction

	  if(self.direction == "left") then
		self.x = self.x + 10
	  end

	  if(self.direction == "right") then
		self.x = self.x - 10
	  end

	  if(self.direction == "up") then
		self.y = self.y + 10
	  end

	  if(self.direction == "down") then
		self.y = self.y - 10
	  end

	end

	function Enemy:CheckDeathPosition()
	  -- Checks enemies current position, if the enemy is out of bounds it will be marked as dead
	  if(self.x < - 50) then
		self.isDead = true
	  end

	  if(self.x > 1000) then
		self.isDead = true

	  end


	  if(self.y < - 50) then

		self.isDead = true
	  end


	  if(self.y > 630) then
		self.isDead = true
	  end



	end

	function Enemy:GetDimensions()
	  -- creates a table of the enemies dimensions, and color {left, right, top, bottom, enemy color}
	  self.dim = {[1] = self.x, [2] = self.x + self.width, [3] = self.y, [4] = self.y + self.height, [5] = self.color}  
	  -- returns the table
	  return self.dim
	end


	function Enemy:Update()

	  self:Move()
	  self:CheckDeathPosition()
	  return self.isDead
	end


The GameController Class is what controls our game logic. It needs to keep track of our score, reset our game, create the game over screen, and create our enemies.

The AddToScore function just adds 1 point to our points variable. This function is called upon an enemies death.

Our AddEnemy function is where things get a bit interesting. We use random numbers to decide the color, and direction our enemies are supposed to move. Before I get into the random numbers, I want to make sure you know that that Vita's random number generator is not so random on its own. I found the same pattern being created in every play through, so I had to use a method to create "randomness." The method that we used is create a random number based off our vita's clock before we assign values for our enemy object. We use LPP System.getTime function. We then take the seconds variable from the function and use it in the math.randomseed function. This will help make our random number generator actually seem random.

After we create our initial random variable we create two new number variables; colorNum which will decide the color of our enemy, and directionNum which decides the direction the enemy will move. This is followed by 2 strings colorString and directionString. Both strings will hold the value assigned by the random numbers. We then use 8 if statements to assign the color values and direction values from our random numbers to our empty strings. The last portion of the function is 4 more if statements that will create an enemy object based off of the decided direction that has been assigned to our direction string variable.

The ResetGame function resets our game, it does this by reseting our timer, points, timeLimit, and resets our players position.

The GameOverScreen function removes our player from the game, and all of our enemies.

_Code_

	GameController = {}

	function GameController:New()
	  gameController = {}
	  setmetatable(gameController, self)
	  self.__index = self
	  gameController.timer = 0
	  gameController.points = 0
	  gameController.timeLimit = 240

	  return gameController

	end

	-- Increases the total score by 1 point
	function GameController:AddToScore()

	  self.points = self.points + 1

	end

	-- Adds an enemy to the screen
	function GameController:AddEnemy()
	  -- We use a random number generator to decide what will be the color of our enemy and the direction they will start in. These 2 variables will hold the number value.
	  h, m, s = System.getTime()
	  math.randomseed(s)
	  self.colorNum = math.random(1,4)
	  self.directionNum = math.random(1,4)

	  -- These two variables will hold the string values of the direction and color our enemies
	  self.colorString = ""
	  self.directionString = ""

	  -- these 4 condition statements will decide the color of the enemy
	  if(self.colorNum == 1) then
		self.colorString = "red"
	  end

	  if(self.colorNum == 2) then
		self.colorString = "yellow"
	  end

	  if(self.colorNum == 3) then
		self.colorString = "green"
	  end

	  if(self.colorNum == 4) then
		self.colorString = "blue"
	  end

	  -- These 4 condition statements will decide the enemy direction
	  if(self.directionNum == 1) then

		self.directionString = "left"
	  end

	  if(self.directionNum == 2) then

		self.directionString = "right"
	  end

	  if(self.directionNum == 3) then

		self.directionString = "up"
	  end

	  if(self.directionNum == 4) then

		self.directionString = "down"
	  end


	  --[[We use these 4 statements to draw our enemy objects based off of their starting direction.
		  We use 4 seperate statements instead of one universial statement because the staring position is based off the direction they are going to move, and I figured 4 condition statements would look a bit cleaner here, instead of in the New function of our enemy class. Though, you could easily put the directionString varible in place of the "up", "down", "left", and "right" string in the function. Then handle the placement in the New function of the Enemy Class.
	  ]]--
	  if(self.directionString == "up") then
		table.insert(enemyObj,#enemyObj + 1,Enemy:New(0,-48,960,48,"up",self.colorString))
	  end

	  if(self.directionString == "down") then
		table.insert(enemyObj,#enemyObj + 1,Enemy:New(0,544,960,48,"down",self.colorString))
	  end

	  if(self.directionString == "left") then
		table.insert(enemyObj,#enemyObj + 1,Enemy:New(-48,0,48,544,"left",self.colorString))
	  end

	  if(self.directionString == "right") then
		table.insert(enemyObj,#enemyObj + 1,Enemy:New(960,0,48,544,"right",self.colorString))
	  end

	end

	-- Resets the game
	function GameController:ResetGame()
	  -- Resets the timer counter, the time limit, the score, and players position. It also removes all of the enemies on the screen.
	  self.timer = 0
	  self.points = 0
	  self.timeLimit = 240
	  table.insert(playerObj, #playerObj + 1, Player:New(450,300))




	end

	-- Creates the Gameover screen
	function GameController:GameOverScreen()

	  for i = #playerObj, 1, -1 do
		table.remove(playerObj, i)
	  end


	  for i = #enemyObj, 1, -1 do

		table.remove(enemyObj, i)

	  end

	  table.insert(gameOverObj, #gameOverObj + 1, GameOver:New())

	end



	function GameController:Update()

	  -- Increases the enemy add timer by 1
	  self.timer = self.timer + 1

	  -- Checks if the enemy add timer is equal too or over the limit
	  if(self.timer >= self.timeLimit) then
		-- Adds the enemy to the screen
		self:AddEnemy()
		-- Resets the timer
		self.timer = 0
		-- Checks if the time limit is over 40
		if(self.timeLimit >40 ) then
		  -- Decreases the time limit by 5
		  self.timeLimit = self.timeLimit - 5  
		end

	  end

	end

Our Score class is fairly simple, its only job is to display a score text on the screen. This class only contains the New and Draw functions. Inside the Draw function, we display the points variable from our GameController class. Other than that, there is not much else to this class.

_Code_


	Score ={}

	function Score:New()
	  score = {}
	  setmetatable(score, self)
	  self.__index = self
	  return score
	end

	function Score:Draw()
	  
	  for i, value in ipairs(gameControllerObj) do
	   Font.print(TextFont, 420, 10, "Score  " .. tostring(gameControllerObj[i].points), Color.new(255,255,255))
	  end
	  
	  
	end

The Pause class is also relatively simple. Our Draw function draws a semi-transparent rectangle to cover the screen, draws text that says paused, and on the bottom of the screen displays my name, and credits the author of the music.

The CheckClose function checks our button presses, and if start is pressed it will mark the the paused screen for removal. We also call our Controller classes GetCanPresses function, since our game is paused and this function is not called while the game is paused.

_Code_

	Pause = {}

	function Pause:New()
	  pause = {}
	  setmetatable(pause, self)
	  self.__index = self

	  pause.shouldClose = false

	  return pause

	end


	function Pause:Draw()

	-- Draws a rectangle over the screen.  
	  self.sprite =  Graphics.fillRect(0, 960, 0, 544, Color.new(0,0,0, 120)) 

	  -- Prints the word pause
	  self.text1 = Font.print(TextFont, 430, 270, "Paused", Color.new(255,255,255))

	  -- Displays credits 
	  self.text2 = Font.print(TextFont, 225, 520, "Game By: The Sucicidal Robot    Music By:8-BitWonder", Color.new(255,255,255))
	end


	function Pause:CheckClose()

	  for i, value in ipairs(controllerObj) do
		-- Checks if start was pressed to close the pause menu
		if(controllerObj[i].startIsPressed == true and controllerObj[i].startCanBePressed == true) then
		  -- Sets the pause screen to close
		  self.shouldClose = true



		end
		-- This function is not called in our index class because of the early return function, so we must call the function here to change the first frame button presses.
		controllerObj[i]:GetCanPresses()
	  end



	end


	function Pause:Update()
	  self:CheckClose()  
	  return self.shouldClose 
	end

The GameOver Class is basically the same as the Pause class. The only real difference is the actual text that is Drawn in our Draw function.

_Code_

	GameOver = {}

	function GameOver:New()
	  gameOver = {}
	  setmetatable(gameOver, self)
	  self.__index = self

	  gameOver.shouldClose = false

	  return gameOver

	end


	function GameOver:Draw()

	  -- Draws a rectangle over the screen
	  self.sprite =  Graphics.fillRect(0, 960, 0, 544, Color.new(0,0,0, 120)) 
	  for i, value in ipairs(gameControllerObj) do
		-- Displays game over text and final score
		self.text1 = Font.print(TextFont, 400, 270, "Game Over Final Score: " .. tostring(gameControllerObj[i].points), Color.new(255,255,255))

		-- Displays the credits
		self.text2= Font.print(TextFont, 225, 520, "Game By: The Sucicidal Robot    Music By:8-BitWonder", Color.new(255,255,255))
	  end


	end

	function GameOver:CheckClose()

	  for i, value in ipairs(controllerObj) do
		-- Checks if start was pressed to close the gameOverScreen
		if(controllerObj[i].startIsPressed == true and controllerObj[i].startCanBePressed == true) then
		  -- Sets the screen to close
		  self.shouldClose = true


		end
		-- This function is not called in our index class because of the early return function, so we must call the function here to change the first frame button presses.
		controllerObj[i]:GetCanPresses()
	  end

	end


	function GameOver:Update()
	  self:CheckClose()
	  return self.shouldClose
	end

