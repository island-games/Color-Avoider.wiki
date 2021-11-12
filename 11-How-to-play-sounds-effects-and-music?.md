LPP makes playing sounds and music rather simple. We will be loading and playing our imaginary song for our game. I will not go too in-depth in explaining this code, since it is not much different from drawing sprites on screen.

_Code_

    musicFile = Sound.openMp3("app0:/song.mp3")
    Sound.init()
    
    function PlaySong()
    -- This would loop our song infinitely
    Sound.play(musicFile, LOOP)
    
    -- This would play the song one time
    Sound.play(musicFile, NO_LOOP)
    
    --  Integers can be used as well to play sounds and music at a set number of times
    Sound.play(musicFile, 4)
    end