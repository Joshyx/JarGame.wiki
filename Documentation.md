To help you making a game with [JarGame](https://github.com/Joshyx/JarGame), I've created a documentation. Here you'll find all the classes you might need and explanation on how to use them.

# Packages
> net.joshix.jargame.main
## Classes
* [JarGame](https://github.com/Joshyx/JarGame/wiki/Documentation#JarGame)
* [Window](https://github.com/Joshyx/JarGame/wiki/Documentation#Window)
\
> net.joshix.jargame.visuals
## Classes
* [Sprite](https://github.com/Joshyx/JarGame/wiki/Documentation#Sprite)
* [AnimatedSprite](https://github.com/Joshyx/JarGame/wiki/Documentation#AnimatedSprite)
\
> net.joshix.jargame.utils
## Classes
* [FileUtils](https://github.com/Joshyx/JarGame/wiki/Documentation#FileUtils)
* [DirectoyUtils](https://github.com/Joshyx/JarGame/wiki/Documentation#DirectoyUtils)
* [MathUtils](https://github.com/Joshyx/JarGame/wiki/Documentation#MathUtils)
* [PythonClass](https://github.com/Joshyx/JarGame/wiki/Documentation#PythonClass)
\
> net.joshix.jargame.events
## Classes
* [InputHandler](https://github.com/Joshyx/JarGame/wiki/Documentation#InputHandler)


## JarGame
> class net.joshix.jargame.main.JarGame

The main class of JarGame.

### Attributes
* **static final VERSION**\
  The current version of JarGame\
  _Type: String_

### Methods
* **static init()**\
  Has to be called at the beginning of the game, makes sure everything is setup correct\
  _Return Type: void_
  
* **static close()**\
  Stops the program\
  _Return Type: void_
  
* **static getUserLocale()**\
  Returns the user's locale, for example `en_US` or `de_DE`\
  _Return Type: String_
  
* **static getDateTime(String format)**\
  Returns the current date & time, formatted as given in `format`\
  [Formatting Options](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)\
  _Return Type: String_
  
* **static getDateTime(String format)**\
  Returns the current date & time, formatted as given in `format`\
  [Formatting Options](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)\
  _Return Type: String_
  
  
## Window
> class net.joshix.jargame.main.Window

The window class of JarGame. Used for everything with windows.

### Methods
* **static createWindow(String title, int width, int height, KeyListener keyListener)**\
  Has to be called to create a window.\
  **Parameters:**
  * title:\
    The title of the window (required)\
    _Type: String_
  * width:\
    The width of the window (required)\
    _Type: int_
  * height:\
    The height of the window (required)\
    _Type: int_
  * keyListener:\
    The KeyListener for the window(optional)\
    _Type: KeyListener_

  _Return Type: void_


## Sprite
> class net.joshix.jargame.visuals.Sprite

The base class for every sprite in the game

### Constructor
* **public Sprite(String filePath, String tag)**\
  **Parameters:**
  * filePath:\
    The path of the Image the sprite is representing\
    _Type: String_
  * tag:\
    The tag of your Sprite. Used to identify it. Usually something like `Player` or `Enemy`.\
    _Type: String_

### Attributes
* **x, y**\
  The x and y coordinates of the sprite\
  _Type: int_
    
* **width, height**\
  The width and the height of the sprite\
  _Type: int_
    
* **tag**\
  The sprite's tag\
  _Type: String_

* **isActive**\
  If the sprite is currently active (drawn to the screen)\
  _Type: boolean_

### Methods
* **setActive(boolean active)**\
  Activates / Deactivates the sprite\
  _Return Type: void_

* **setPos(int x, int y)**\
  Sets the position of the sprite to the given x and y\
  _Return Type: void_

* **movePos(int x, int y)**\
  Adds x and y to the sprite's position\
  _Return Type: void_

* **setSize(int width, int height)**\
  Sets the sprite's width and height to the given parameters\
  _Return Type: void_

* **collidesWith(Sprite other)**\
  Checks if the sprite currently collides with the sprite given in `other`\
  _Return Type: boolean_

* **getCollidingSprites(String tag)**\
  Returns a list of all sprites currently colliding with this sprite\
  If a tag is given, only sprites with this tag are returned\
  _Return Type: List\<Sprite\>_

* **destroy()**\
  Destroys the sprite\
  **THE SPRIE CANNOT BE REACTIVATED! DO NOT CALL THIS WHEN YOU'RE NOT SURE!**\
  _Return Type: void_