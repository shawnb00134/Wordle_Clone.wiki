<h1>Welcome to the World of Wordle Clone</h1>

![wordle](https://github.com/user-attachments/assets/22d12ace-8e0d-45b6-baf7-32368a05d396)

<p>This project is a clone of the well known game, Wordle. Worked on by Aayush Adhikari and Shawn Bretthauer.</p>
<p>In this C++/CLI clone of the game, we were tasked with recreating the game in visual style and mechanics from scratch. We learned about using Windows Forms with CLI to pull information from forms, interactivity with a GUI and menus, implementing a data structure of our choosing to store our dictionary, parse the information, and store the user information out in a file.</p>

<hr>
<h3>How To Play:</h3>
<p>Sign in with your username.</p>
<p>Start typing on your keyboard or on the game screen.</p>
<p>When you have five letter, enter the word to see if you guessed correctly. If you use your keyboard there is not need to worry about using your mouse to click on the Enter button as it will become in focus and you can just hit Enter on your keyboard.</p>
<p>If you guessed correctly or have used up your 6 attempts the New Game button will become in focus and you can hit Enter on your keyboard to start a new game.</p>
<ul>
<li>Green: Correct letter in the correct spot.</li>
<li>Yellow: Correct letter in the wrong spot.</li>
<li>Grey: Letter not in the word.</li>
<li>Red: Not a word. Try again.</li>
</ul>
<p>You have 6 attempts to guess the word.</p>
<p>To enable/disable the reuse of letters please go to Settings -> Duplicate Letters.</p>

<hr>
<h3>Details:</h3>
<p>How to turn on/off Cheat Mode:
The textbox with the correct word which is displayed when game is won and lost, can be made visible throughout the game. The boolean value true has to be passed to enableCorrectWordDisplay function, which defaults to false, in WordleMainForm.h at Line 1598.</p>

<hr>
<h3>Data Structure Details:</h3>
<p>We decided to stick with a hashmap in conjunction with a vector for our data structure to store our dictionary. This allowed us to keep track of the size of the word as our key, and a list of words that meet that specific size. With the default word size of 5, we only needed to pull the vector value for only one key to pull our random word.</p>

<hr>
<h3>Wow Factor!</h3>
<p>As you may or may not have seen upon launching the game, we have Dark Mode! If your system does not have dark mode enabled, you can set it in the game by going to Settings and selecting Dark Mode.</p>
<p>Next up you must win or lose a game to hear our next Wow Factor, because we have sound.</p>