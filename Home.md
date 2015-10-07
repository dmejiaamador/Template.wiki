Welcome to the Template wiki!

You'll be making a web game using the ([Phaser frame work](www.phaser.io)) 

# Getting Started

I have taken care of creating the initial files you will need so all you have to do is download this repository as zip file, and transfer all the files to your copy of the game on the computer.

# Intro to Phaser
  While I've taken care of most of the boiler plate( starter code) for you but there are somethings you will need to know about how Phaser operates. 

## States
 Phaser has this cool thing it calls game states. Working with states has many benefits, like access to prebuilt functions phaser gives us in the StateManager and help organize your code. I'll be covering what each state in this files does. You can create your own Game states as well but these are just some general examples 

# adding images
To add a Sprite(a character, enemy, or collectable) you want to type something like this 
 - var <the name of the Variable> = this.add.sprite( <x position> , <y position> 