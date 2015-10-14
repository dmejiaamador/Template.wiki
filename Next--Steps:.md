#Adding images

Before you can create a sprite or use an image, you have to load it into the game. This Should be done in your ***Preload.js*** within the preload method and only with in the preload method. 

Preload.js is where you will load all the images that will be used in your game. Now lets look at the code.

your preload.js should look like this 

```javascript
Template.Preload = function (){};

Template.Preload.prototype = {
    preload: function() {
     
        this.load.image('background', 'assets/images/background.png');
        
        
    },
    create: function() {
        this.state.start('MainMenu');
    }
   
};
```

Notice the line that says.

```javascript
 this.load.image('background', 'assets/images/background.png')
```
This is the function you need to use when you want to load an image into phaser's cache (Phaser's assets library)
This function takes 2 parameters: 
The first is the key or the name you want to give the image you are loading. I give this picture the name "background". This means that when I want to use this image I will have to make a reference to 'background'

The second is the path to the Actual image you want to load. 'assets/images/background.png' means that with in your game folder you will find the background.png image within the assests and images folders.

When you are using this function you will have to provide your own parameters.