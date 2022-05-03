Welcome to the TeamFWordle wiki!

Summary
 - Wordle game where a word is randomly selected and the user has six tries to guess the word.
 - The word is five letters long.
 - Each user will create a profile (that the system will generate for them) and save their stats.
 - Each user can sign in using their pre-existing username and their data will be loaded directly from a 
   save file
 - There is a toggle that will allow the user to begin guessing words that may, or may not, contain 
   duplicate letters within the word
      - If this option is not toggled, then user will guess a random word that does not contain duplicate 
        letters

Displaying Solution in the GUI for testing purposes:
 - #define DIAGNOSTIC_OUTPUT will be the conditional rendering of the Wordle answer in GameBoardWindow.cpp.

Data Structures used:
 - Mostly either used simple arrays, or a vectors to store users / words. We chose this method because of 
   the simplicity to implement, and O(n) time complexity. The Words list contains a very large amount of 
   words, and it's still snappy.

WOW
 - Easily enough, we were able to introduce a bar chart to allow the user to visualize their guess 
   distributions. Each bar will be labeled as the ("x tries") and to the right of the bar chart will be 
   the amount of times that they guessed the word in x tries. The table will resize automatically and 
   scales the bars up and down depending on how much data is being rendered.


 --> Login screen
![login](https://user-images.githubusercontent.com/85714226/166419302-7c789436-7f89-4ee5-8580-ea12cd684e54.png)



--> Game Board
![GameBoard](https://user-images.githubusercontent.com/85714226/166419339-7143fd94-f223-47ed-87dd-bb4b93302a3c.png)


 --> CLick Okay to begin a new Game, cancel to close application
![image_2022-05-03_034328549](https://user-images.githubusercontent.com/85714226/166419253-da9dd349-02de-4894-83a9-a1ac98b62a28.png)


