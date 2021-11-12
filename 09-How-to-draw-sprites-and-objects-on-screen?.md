Now that you understand what makes a game work, we must draw all of this logic on screen. You cannot have a game without some kind of graphical feedback for the player. I hold the belief that no matter how powerful the system you are developing on, we must always conserve our resources, especially our precious ram. Because memory is always scarce, I recommend keeping all of your sprites and objects on as few sprite sheets as possible. This will ensure that blank spaces on your sprite sheets will be minimal, and you hopefully will not have to worry too much about managing your ram (unless you are making a huge game).

Before we start drawing images from our sprite sheets I want to discuss using LPP built in shape drawing functions.

_Code_

    function Draw ()
    -- Starts the drawing process, this must be called every time before you start drawing on the screen.
    Graphics.initBlend()
    
    -- This clears the last before we start drawing the new location of our sprites
    Screen.clear()
    
    -- This draws a red filled rectangle. Its top left corner is at (20, 100), top right at (50,100), bottom left at(20,130) and bottom right at (50,130)
    Graphics.fillRect(20, 50, 100, 130, Color.new(255,0,0))
    
    -- This draws a red outline rectangle. Its top left corner is at (300, 100), top right at (330,100), bottom left at(300,130) and bottom right at (330,130)
    Graphics.fillEmptyRect(300, 330, 100, 130, Color.new(255,0,0)) 
    
    -- This function draws all of our sprites on the screen.
    Screen.flip() 
    
    -- This ends our drawing process, we want to make sure we call this or else we can crash our game.
    Graphics.termBlend() 
    
    end
    
    Draw()

There a few other built in drawing functions, such as drawing a line, circle, or a pixel, but I don't really care to cover it since it is not much different than drawing our rectangles. Instead, I would like to move onto loading sprites and drawing sprites. As I have stated before, it is best to keep the amount of image files to a minimum, so you should keep as many sprites on 1 sheet as possible. Sprite sheets should also be squares and powers of 2. Ex:(128x128, 256x256, 512,512, 1024x1024, 2048x2048). The vita may be able to handle 4096x4096, but I am unsure about the its limitations.

My next example is going to use 2 hypothetical sprite sheets. We will call them spritesheet1.png and spritesheet2.png. Spritesheet1.png will contain only 1 image (so it is not technically a true sprite sheet, but for the sake of an example just go with it), while spriteshet2.png will contain multiple frames and objects. First thing we have to do is load the image files. We only have to do this once, and as long as your game does not contain too many sprite sheets, we can actually load them all at the start of our game. If your game contains too many sprite sheets, then you would have to use some sort of library system to load sprite sheets when needed, which I will not be going over in tutorial.

_Code_

    -- These 2 functions will load both of image files. 
    spriteSheet1 = Graphics.loadImage("app0:/spritesheet1.png") 
    spriteSheet2 = Graphics.loadImage("app0:/spritesheet2.png") 
    
    
    function Draw()
    Graphics.initBlend()
    Screen.clear()
    
    -- This will draw the entire image file of spritesheet1.png. The Images top left corner would be placed at (400, 250).
    Graphics.drawImage(400, 250, spriteSheet1)
    
    -- This will draw a portion of our image file on screen. 
    Graphics.drawPartialImage(100, 100, 0, 0, 32, 32, spriteSheet2) 
    
    Screen.flip() 
    Graphics.termBlend() 
    
    end
    Draw()