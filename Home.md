# Lab 10- Android Programming

## By: Alyssa Kelly, Greta Phillips

### Summary
The goal of this lab was to explore the history of the Android system and how it came to be, as well as experiment with an App Inventor software developed by MIT in order to create Android applications. After a short presentation about the history of the development of Android, the task was to use the aforementioned software to come up with an idea for an application to develop that served a specific purpose. 

The idea decided upon was an android game based on the popular arcade game "Wack-A-Mole". Due to time constraints and copyright purposes, the developed app does not possess all of the features that the arcade game does. The "Mole Mover" game possesses a grid containing hidden cartoon mole images, and by pushing a button, the mole randomly disappears and reappears at a different position on the grid. This game will be utilized as a source of entertainment for adults and children of all ages.
 
### Materials
* Android Emulator

An Android Emulator was used to view the constructed application as if it were on an android device.
 
Figure 1 depicts a the app functioning on the android emulator.
![_figure 1_](https://github.com/apke227/BAE-305-LAB10/blob/master/Mole%20Emulator%201.png)

Figure 2 depicts the random moving of the mole from one position to another.
![_figure 2_](https://github.com/apke227/BAE-305-LAB10/blob/master/Mole%20Emulator%202.png)

Figure 3 depicts the mole moving to yet another random position.
![_figure 3_](https://github.com/apke227/BAE-305-LAB10/blob/master/Mole%20Emulator%203.png)

### Assembly Procedures

Figure 4 shows the display layout of the 'Mole Mover" Game.

![_figure 4_](https://github.com/apke227/BAE-305-LAB10/blob/master/Design%20Screen.png)

In order to assemble the "Mole Mover" application, a button user interface, sensors, images, and layouts had to be implemented into the designer component of the App Inventor software. The application required the upload of 9 images of cartoon moles and 9 images of a blank white screen, arranged in a 3x3 matrix with each matrix position assigned to a button, as well as a user operated button to the viewer. 


Figure 5 depicts the programming blocks of the "Mole Mover" application.

![_figure 5_](https://github.com/apke227/BAE-305-LAB10/blob/master/Blocks%20Screen.png)

To command the physical functioning of the application, programming blocks for each component uploaded to the design board had to be connected effectively and efficiently. To achieve the movement effect of the mole, a cartoon image of a mole was placed at each spot along the 3x3 matrix accompanied by an image of a blank white screen. Each button in the matrix was initially set with the image of the blank white screen. When the android emulator initializes, or when the user operated button labeled "Mole Mover" is pressed, the code will call the "random mole" function. This function is an if loop that utilizes a random number generator, generating a random number between 1 and 9 (one for each spot on the image matrix) and with each press of the button or each initialization of the emulator, the loop changes one position on the matrix from the initialized blank white screen to an image of a cartoon mole. This process is repeated for each press of the user operated button as well as each re-initialization of the application.

### Test Equipment
* Android Emulator 

### Test Procedure

In order to test the validity of the code to drive the application, the android emulator was used. After each addition to the program block, the application was run through the emulator to troubleshoot the appearance of the mole. When the program did not function after the addition of another block, the scope of the application was reconsidered. This process was repeated until the application functioned as desired.

### Test Results

The result of the variation and addition of blocks was an indication of how well the application was working. If the addition of a block did not produce the desired effect of a cartoon mole image, then the indication was to re-examine the if loop mentioned in the assembly procedures section. The eventual result of these repeated tests was the application functioning as desired. In order to trouble shoot some of the difficulties, the random number generator function was examined, as well as the initial button states. 

### Discussion

Overall, the most challenging task of this lab was both coming up with an idea for an application as well as discovering how to put the logical puzzle pieces in order so the program was executed as intended. The original idea constructed was to mimic the "Whack-A-Mole" game exactly, however, with the difficulty in calibrating and utilizing the timer function in the desired way, the "Mole Mover" application was much more attainable and feasible within the time provided. Implementing the random number generator allowed the mole to move to randomly assigned button positions rather than a set sequence and made the game more entertaining and engaging. Overall, the application functions to it's described parameters and caters to the audience it was designed to. 
