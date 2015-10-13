Welcome to the Template wiki!

You'll be making a web game using the [Phaser frame work](https://www.phaser.io)

# Getting Started

I have taken care of creating the initial files you will need so all you have to do is download this repository as zip file, and transfer all the files to your copy of the game on the computer.

# Intro to Phaser
  While I've taken care of most of the boiler plate( starter code) for you but there are somethings you will need to know about how Phaser operates. 

## States
If you were to think on you game as a book, each state is a chapter. In chapter one you might introduce your main character and the world he lives in. If your are making a game, your first "chapter" would be  the main menu or even the loading screen. 

Using states you can separate and organize your code into segments. One state for Loading all your assets, one for the main menu, and one for the game itself.  One important think to remember is that you can only have **one state active at a time.** This means that things like the player, enemies, coins and other similar things should be a state. They should be INSIDE the state, not a state itself.

### Creating a State 
To create a state in Phaser, first you want to  create a new JavaScript file. For example if you want to  create  a  state that will a load all you images and animations, you want to call it Preload.js (you can call it what ever you want but its best to name it after what it's supposed to do)

This is how you create a state
 
# adding images
To add a Sprite(a character, enemy, or collectable) you want to type something like this 
 - var <the name of the Variable> = this.add.sprite( <x position> , <y position> 