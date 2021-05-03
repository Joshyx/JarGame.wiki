To help you making a game with [JarGame](https://github.com/Joshyx/JarGame), I've created a documentation. Here you'll find all the classes you might need and explanation on how to use them.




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