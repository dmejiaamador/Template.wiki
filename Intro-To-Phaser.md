
#States
Think of states like chapters in a book. One chapter introduces you to the main character in the story, tells you about the world the character lives in and maybe some details about their life. 
Every chapter that follows helps you progress the story along.
States work in the same way. You want will have one State that sets all the nitty gritty parts of the game up. for example you have a State called Boot.js that takes care of such things. It creates the game, tells the web browser how big the game is going to be and then moves on to the next State after it has finished doing its job. 

## How to create a State 
You can create as many states as you want. You can have one for each level or one Game state that will contain all the code that makes the game work. That's up to you to decide. One important thing to remember is that you can only have one state running at a time. This means that if you have a state MainMenu and A state called Game, Phaser won't allow you to run both states at the same time.

## The Code
Every state follow  this basic format
***CODE EXAMPLE A***
```JavaScript
//one global instance of the game.
var MyGame = {};


MyGame.StateA = function (game) {
    this.player = null;
};

MyGame.StateA.prototype = {
    preload: function () {
        // Load assets
    },
    
    create: function () {
        //Create game objects
    }
};
```

so lets say you want to create a MainMenu state called mainMenu
the you code should look like 

***CODE EXAMPLE B***
```JavaScript
MyGame.mainMenu = function (game) {
    this.player = null;
};

MyGame.mainMenua.prototype = {
    preload: function () {
        // Load assets
    },
    
    create: function () {
        //Create game objects
    }
};
```

Notice that I only use 
```JavaScript
//one global instance of the game.
var MyGame = {};
```
once. You only need this line of code in one State, preferably in the Boot.js. Every other state that follows Boot wont need to have this. You already have most of the starter code so you only need to worry about the making sure every state you create is similar to the ***code Example B***
 

***MyGame*** is just a simple name I gave my game. You will need to change that to the name of your own game. 
 

