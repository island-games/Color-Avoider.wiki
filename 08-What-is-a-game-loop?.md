The game loop is what updates our game logic, and redraws our sprites on screen each frame. We achieve this constant update by creating a while loop. We use a while loop over any other loop because it will repeat infinitely if its conditions are never met.

If we leave our game logic in just the while loop it will update as fast as our processor will allow, which can result in an extremely erratic frame rate, which may make our game unplayable. To get around this we will use LPP’s timer class and set a simple if statement to check the amount of time passed since the last update. Most gamers prefer their game to update 60 times per second or 60 fps, which means every .0167 seconds our game loop must update each object on screen. At the end of the if statement we want to make sure we reset our timer.

The first thing we update in our game loop is our controller class. Our controller is our exception to the rule of the game timer. We want our controller to update as often as possible, and catch every player input, so we will leave our controller update outside of our timer condition statement. If we place our controller logic in our timer condition, it can result in missed inputs and sticky/delayed controls.

Below is an example of a simple 'game loop' featuring the Lpp timer.

_Code_

    -- Creates a new timer named timerObj at the start of our program
    timerObj = Timer.new()
    x = 0
    
    function Update()
    x = x  + 1
    end
    
    -- Creates an infinite loop
    while(true) do
    
    -- Checks if enough time has passed to update game logic
      if(Timer.getTime(timerObj) >= 16.7) then
      -- Resets the timer, always reset the timer before executing any game logic, since executing game logic can take a lot of time, and you want the timer to execute again as soon as possible. If you reset the timer after your logic has executed, it may result in low fps.
        Timer.reset(timerObj)
      -- Calls the update function
        Update()
    
    end
    
    end