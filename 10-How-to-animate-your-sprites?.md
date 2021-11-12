So now we drew our graphics on screen, but there is no life to them, they are boring. Animation is going to take a combination of our previous topics. For this example our imaginary sprite sheet will feature 4 frames on a 128x32 sprite sheet. First thing we are going to do is declare a variable for our game objects current frame.

In our draw frame we will update the current frame count. Each if condition statement will check for the current frame count. If our currentFrame variable meets the requirement it will draw the frame.
At the bottom of our Draw function is a check which will reset our frame count if our currentFrame variable exceeds our given number. This will ensure that our animation will loop, instead of ending on the last frame.

_Code_

    Player = {}
    image = Graphics.loadImage("app0:/playerSprite.png")
    
    function Player:New()
    player = {}
    setmetatable(player, self)
    self.__index = self
    player.x = 0
    player.y = 0
    player.currentFrame = 0
    return player
    end
    
    function Player:Draw()
    self.currentFrame = self.currentFrame + 1
    
    Graphics.initBlend() 
    Screen.clear() 
    
    if(self.currentFrame == 1) then
    Graphics.drawPartialImage(self.x, self.y, 0, 0, 32, 32, image) 
    end
    
    if(self.currentFrame == 2) then
    Graphics.drawPartialImage(self.x, self.y, 32, 0, 32, 32, image) 
    end
    
    if(self.currentFrame == 3) then
    Graphics.drawPartialImage(self.x, self.y, 64, 0, 32, 32, image) 
    end
    
    if(self.currentFrame == 4) then
    Graphics.drawPartialImage(self.x, self.y, 96, 0, 32, 32, image) 
    end
    
    if(self.currentFrame >= 4) then
    self.currentFrame = 0
    end
    
    Screen.flip()
    Graphics.termBlend()
    end