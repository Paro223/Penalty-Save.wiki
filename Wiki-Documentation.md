## Penalty Save
ECE 287 Final Project by Paro Chaudhuri. Made for the DE1-SoC board in Verilog using Quartus.


# The Problem
I've always loved soccer, and penalty kicks are my favorite part of a game. It's just the shooter and the goalie, and the goalie pretty much has to guess. So for my project I wanted to make a penalty game where you play as the goalie. The computer shoots left, middle, or right, and you press a button to dive and try to save it. There are 5 kicks, and every kick is faster than the last one.

I know it’s not much compared to what others may have done, but I wanted to keep it simple and make something I'd actually want to play.


## Background
Here are the few things I had to learn and tweak to make this work:

- VGA: a monitor draws the screen one pixel at a time, left to right and top to bottom, 60 times a second. For 640x480, you need a 25 MHz clock instead of 50, and the board has to tell the monitor when each line and frame starts. I used this as a resource:  https://projectf.io/posts/video-timings-vga-720p-1080p/


- FSM: the game is always in one state, like waiting, ball flying, save, or goal, and it moves to the next one when something happens.


- LFSR: a shift register with some XOR gates that makes numbers that look random. I used it so the shots aren't predictable and are random, unless you turn on 2-person mode (which is my favorite). (more info)


## How this was built

- Controls: KEY1 starts, KEY3 dives left, KEY0 dives right, and SW0 is reset. If you flip SW1 up, a friend can aim the shot with SW9 (left) or SW8 (right). The HEX displays show the round, saves, goals, and your best score, and the LEDs light up for each kick you saved.

- The board clock is 50 MHz, so I divide it down to 25 MHz for VGA, and everything runs on that one clock. The VGA controller counts across and down the screen, and once every frame it sends a "frame tick". The ball and goalie only move on that tick. The renderer looks at every pixel and decides what color it should be (ball, goalie, net, grass, and so on).

-The game FSM has 6 states. IDLE waits for you to press KEY1. READY waits 1 second, and then the LFSR picks where the shot goes. In FLIGHT, the ball moves and you get one dive. If the ball touches the goalie, it's a SAVE, and if it gets to the net, it's a GOAL. After 5 kicks, it goes to OVER, and you can press KEY1 to play again.

- Each file in src/ does one job: vga_controller.v (screen timing), debounce.v (buttons), lfsr.v (random shots), game_fsm.v (game rules and score), ball.v and keeper.v (movement), collision.v (save or goal), renderer.v and text_overlay.v (drawing), and seven_seg.v (score display). penalty_top.v connects it all to the board.

- The ball is just a small square drawn at a stored x and y position. Once every frame, the code updates that x and y a little bit. The screen then redraws the ball at its new spot, and because this happens 60 times a second, it looks like the ball is moving smoothly.

- Each letter is stored as a small grid of dots, like a tiny pixel picture. The game picks which message to show, like SAVE! or GOAL!. As the screen is drawn, any pixel that lands on a dot of a letter gets lit up, so the words show up on the screen.

## If you want to build on this:

I would really appreciate it if someone built on this and kept me updated, for example, sound and crowd noises, the kicker having an idea of where the keeper will go based on past dives, and any other suggestions you might have for me. 


## Results: (Last compile, may differ)
Errors
0
ALMs
387 / 32,070 (1%)
Registers
186
Pins
96 / 457

Getting it onto the board wasn't smooth at first. The Programmer kept failing until I hit Auto Detect and picked the second device in the chain, because I didn't pick the FPGA. Then the monitor showed nothing until I realized I did not have a VGA input or the SW0. Small things, but they took me a while.
The difficulty turned out how I hoped. On the first kick, you have about 750 ms to dive. By the last kick, you only have about 183 ms, which is faster than most people can react to, so you really have to guess, just like a real goalie.

## Video and Pictures
<img width="3024" height="4032" alt="IMG_5620" src="https://github.com/user-attachments/assets/55d5e0ad-519f-4c3d-8153-83fe92a011d4" />
<img width="3024" height="4032" alt="IMG_5626" src="https://github.com/user-attachments/assets/91bd8e94-9a15-42dc-8b7f-30bdc7143703" />
<img width="3024" height="4032" alt="IMG_5622" src="https://github.com/user-attachments/assets/455d5d68-2236-42ea-b343-1076bf3b7cc5" />


Demo video: (url)](https://youtu.be/llYnAVYO-cc)


(photo of the full setup)
(photo of the board and score)
(photo of the SAVE screen)


## Conclusion

A penalty kick game that runs completely on the DE1-SoC. It uses an FSM for the game, an LFSR for random shots, and some simple math to move the ball and check for saves. I started by just getting a picture on the screen and then added one piece at a time. I learned a lot about Quartus and how hardware actually draws things on a screen, and I'm really happy I ended up with something I actually enjoy playing.


## Citations

- VGA timing numbers from https://projectf.io/posts/video-timings- vga-720p-1080p/, used in vga_controller.v:
- https://madlittlemods.github.io/vga-simulator/ Used as well
- LFSR taps from Wikipedia, used in lfsr.v: https://en.wikipedia.org/wiki/Linear-feedback_shift_register
- Pin names and locations from the DE1-SoC manual and ECE 287  Lab 1 files (DE1_SoC.v and the Quartus tutorial).
- I looked at Crossy the Cricket from last year to see how to lay out the report and how the report should be formatted. 
- Final Kick Online as original game idea (iPhone, Android availability)
- https://www.reddit.com/r/FPGA/comments/b40uqt/beginner_tips_for_quartus_and_questa/ (used to see past users' struggles and any potential problems they may have encountered as a student)


## Credits
Help of AI

- I used Gemini and Claude as AI assistants, as it helped me search up things real time while working through the project. To start off I asked it to find me different projects so I could get a sense of where to start and what format to use. Then I wrote all my ideas down for a game and asked it if would be a feasible project. I then had it create the basic backbone and added a list features that I found online and through past labs that I would like to implement, like the clock mechanisms,  the random shot chooser, and the VGA display. AI was very helpful in helping me with compiling issues as well as my board. After the demo, I made sure to go through the final code, understand the mechanisms, and added some comments where I felt it was necessary for my understanding. I also tested it myself multiple times and had AI run some sims as well. 

Original Work 

- Even though AI was a huge help, I did not let it dictate my work. There were moments where AI suggested keeping it simpler, like not changing the speed of the ball as the fourth penalty arrives; I decided it would be more realistic and more fun that way. I came up with the whole idea of the whole game and used AI as a helping tool, like other engineers do, to better understand a topic. I also added the two-player mode as I felt it would be a great addition. I encountred a lot of issues, but tried to understand them all and then with the help of AI I fixed them, tested the game over and over again, got the perfect ball and net size, and made sure the board could handle all the controls. 

Overall, it was a great experience, and seeing myself spend time to create this has been a highlight of my life. I've only ever seen these in movies, but after this, I feel like one of those characters myself. 

