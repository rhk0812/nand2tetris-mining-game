[using free pass for this assignment]

This project contains:
- KimReyProject9 — mining escape game written in Jack programming language for Nand2Tetris Hack Platform

Background: the player explores 10x10 mine map, breaks rock clusters to collect gems, avoids hidden TNT, and attemps to safely reach the exit while maximizing score. When hit TNT, the game ends.

Architecture: 
-Main.jack: create, start the game
-Game.jack: control game loop, handles win/lose condition
-Mining.jack: generates mine map, creates rock clusters, handle scoring system
-Player.jack: process keyboard input, controls movement and mining action
-Sprites.jack: stores bitmap data

How to Run:
- convert .jack files into vm files and then run in Nand2Tetris VM emulator and press any key to start playing the game



