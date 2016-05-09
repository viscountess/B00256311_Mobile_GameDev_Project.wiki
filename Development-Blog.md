This page will be for my development blog for logging my game progress.

9th May 2016

Had to extend my workload. This past week has been extremely stressful for me unfortunately. A lot of my time was spent implementing weeks’ worth of work into my other group project to fulfil another deadline. This had really stressed me out as well as I very frustrated.
However, once I had this finished I managed to continue with this. I’d realise I wasn’t going to implement any of the battle side of the game. So I wanted to get at least the match 3 part working as it should. So I’d managed to get my assets displaying on screen and create a block. So the easiest way for me to do this was name the blocks as ‘block1’, ‘block2’ etc. And then when just find the block image with the name ‘block’ and the variation number. And then find the filename with that name. I was really pleased that worked.
I had managed by the end of the day, that I was able to include a fully functional match 3 game with basic animations and a simple main menu. I like to think that if I can continue then I can implement more of the features I wanted, but for now I shall submit.

29th April 2016

I had to just restart the code as the tutorial I had found were very confusing. So I had found a new tutorial: 
http://www.emanueleferonato.com/2014/06/18/creation-of-a-match-3-game-like-farm-heroes-saga-using-any-language-step-3-adding-tiles-to-stage/
This explained it in a way that I understood better. So I changed the code completely to have one variable container called BattleQ and then the code then uses this to call the function it needs. Everything started falling into place after I did this. I had also looked at match 3 algorithms to assist me with the logic also.
I was quite pleased with myself this week as I felt like I was on a “roll”. I’d managed to fix the background by just adding in:
//Scaling options
this.scale.scaleMode = Phaser.ScaleManager.SHOW_ALL;

//Have the game centered horizontally
this.scale.pageAlignHorizontally = true;
this.scale.pageAlignVertically = true;

I’d also decided to separate the preload with the GameState. I thought this would be easier to manage, especially since I thought I would loading a lot of assets for the main game. I’d realised I was going to be over my deadline. However, I’d managed to just represent the grid by just numbers within the console. And I can manually re-populate the grid and re-assign a random number in each of the cells. I’d also implemented a reserve grid as well, I realise that when the block refill, I need to have a grid of the same size so this blocks fall onto the main grid. So that its just the reserve grid that re-populates and not the main grid that’s on show to the player. I’d also added in functions that checks if a block is adjacent and is chained. And I can also now find all the chains in the grid and drop blocks. I was also pleased that I’d managed to get the basics working in my code without user input or displaying on the screen. These would probably be my next steps.

22nd April 2016

My health had unfortunately cause me to have a setback, especially since it had gotten worse this week. And with the other group work I had to spend a lot of time implementing other people work that should’ve been done by that group member. Just a number of things overwhelming me this week.
I am having a re-look at the code, as I am still getting errors that I really wasn’t understanding. I think I have confused myself. I have a funny feeling that I may have to restart this. I was having an issue with the background image and just displaying images in general. It was for some reason, repeating my image as a tile and it is hugely offset, despite the starting position being (0,0).

15th April 2016

I was following an article that also attempted to make a puzzle quest clone:
http://www.lostdecadegames.com/puzzle-punk-a-postmortem-on-a-failed-puzzle-q/
I’d started to attempt his example of how he setup the match 3. Using his base code as a reference, and setting up the scene in webstorms. However, I was getting some issues with undefines and when I have tried manually putting in the functions in the chrome debug screen, did doesn’t recognise them. I am wondering if I am not understanding the debug tools or javascript in some way. I was unfortunately in hospital over the weekend as I had the flu and it had affected my asthma greatly. So I believe I haven’t been at my best this week. I am going to try and re-evaluate how to continue as I still haven’t recovered.

8th April 2016

I’d collected some placeholder art for now. I did make a title of BattleQuest in photoshop. If I have time, I may make this animated in some way – might be cool if I can. We will see.
I have tried looking into just setting up an initial scene in unity, however, I couldn’t find much resources in setting up an initial match 3 scene in javascript in Unity. I could only find lots of resources to do this in C#. I think to not waste any more time in this, I may just switch back to webstorms. I shall quickly re-setup the scene in webstorms.

1st April 2016

Can’t wait to get started on this project. My issue is where to start. I really wanted to try and look at other software/engines to use instead of webstorms. I was thinking of using something like Unity or maybe using shadertoy for the WebGL shaders. However, I don’t think for the small timescale I have I wouldn’t be able to implement any 3D aspects to the game. So I may continue on with using Unity. However, I will use this week to see if I can implement an initial scene by researching some resources on how to do this. The only thing I am really worried about is that I wont be able to implement everything that I said in my initial documentation. As now after I review it, I realise that I maybe over ambitious with a lot of features I wanted. So as I am working individually, I may see how much I manage to implement. Another thing I am worried about is my other group coursework. I find that I am experiencing quite a bit of stress with other group members in my other coursework not doing their part of the work. I am worried that my time may be used to over compensate my other module’s work. I will try not to be overly stressed by this. As I am glad that I am only working individually on this project.

