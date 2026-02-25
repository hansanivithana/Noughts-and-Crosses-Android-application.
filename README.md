# Noughts-and-Crosses-Android-application.
A classic, lightweight "Noughts and Crosses" (Tic-Tac-Toe) game built for the Android platform. This project  Android Studio concepts and basic mobile game logic.

Features ---
Classic 3x3 Gameplay: A clean, responsive 3x3 grid interface built with nine interactive buttons.
Single-Player Mode: Play against an automated computer opponent designed to identify and block your potential winning moves.
Intelligent Game Logic:

Automatic detection of win conditions across rows, columns, and diagonals.

Draw detection when the board is full with no winner.

Menu Options: A "New Game" option located in the top-right overflow menu to reset the board at any time.

Clean UI: Uses the AppCompat design for consistent visibility and performance across different Android versions.


How to Play-----
Start: The app will display the prompt: "Click a square to start."

Your Turn: Tap any empty square to place your Nought (O).

Computer Move: The computer will automatically place its Cross (X) immediately after your turn, attempting to block your path to victory.

Reset: Tap the three dots (menu) in the top-right corner and select New Game to restart the match.


Future Improvements
Advanced AI: Extend the canComputerWin() method to evaluate all possible winning combinations for the program.

Strategic Play: Implement logic to prioritize high-value squares (like the center or corners) to make the computer more challenging.

Move Optimization: Reorder game logic to prioritize the computer's own winning moves over blocking the player's moves.


Technology Stack-----
IDE: Android Studio , Language: Java ,UI Layout: XML (Extensible Markup Language) , Min Platform: Android API 30
