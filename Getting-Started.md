This will be a quick tutorial in how to use [JarGame](https://github.com/Joshyx/JarGame) to make a game.


### Step 1: Setup
Make sure you have downloaded [JarGame](https://github.com/Joshyx/JarGame) and imported it into your project.
Create a Main class with a main() method which will be run at the start of the program.
Now, import net.joshix.jargame.main and write JarGame.init() at the beginning of your main() method.\
Your code should look like this:

```java
import net.joshix.jargame.main.JarGame;

public class Main() {
   public static void main(String[] args) {
      JarGame.init();
   }
}
```
Now, when you run the program, you should see something like this in the console: `JarGame v1.2 loaded succesfully`

### Step 2: Creating a window
To create a window, simply import net.joshix.jargame.screen and call Window.createWindow(TITLE, WIDTH, HEIGHT) after the JarGame.init() method.
Window.createWindow(TITLE, WIDTH, HEIGHT) takes in three parameters:
* TITLE is the title of the window, you can just use the name of your game as a String
* WIDTH is the width of your window as an integer
* HEIGHT is the height of your window as an integer

Your code should look like this:
```java
import net.joshix.jargame.main.JarGame;
import net.joshix.jargame.main.Window;

public class Main() {
   public static void main(String[] args) {
      JarGame.init();

      Window.createWindow("My Own Game", 1920, 1080);
   }
}
```
When you now run the program, a window should open with the given width, height and the name of your game.

### Step 3: Drawing on the window
Now we will look at how you can draw shapes on the screen. First we will create a while()-loop after the Window.createWindow() function. This will be our GameLoop. In this loop, you can write Window.drawLine(X1, Y1, X2, Y2). Window.drawLine(X1, Y1, X2, Y2) takes in four parameters:
* X1 is the x-coordinate of the beginning of your line
* Y1 is the y-coordinate of the beginning of your line
* X2 is the x-coordinate of the end of your line
* Y2 is the y-coordinate of the end of your line
You can put in whatever you want. In this example I'm writing Window.drawLine(10, 50, 342, 1043). _Tip: You can use Window.setColor(Color color) before you draw sth to change its color_
```java
import net.joshix.jargame.main.JarGame;
import net.joshix.jargame.main.Window;

public class Main() {
   public static void main(String[] args) {
      JarGame.init();

      Window.createWindow("My Own Game", 1920, 1080);
  
      while(true) {
         Window.drawLine(10, 50, 342, 1043);
      }
   }
}
```

### Drawing Sprites (Images) on the Window
In JarGame, images are represented through sprites which you can draw on the window. To use sprites, you need to import net.joshix.jargame.visuals.Sprite. Now you can create a new variable of type Sprite after the Window.createWindow() function:
`Sprite player = new Sprite("assets/player.png", "player");`. The first parameter is the path to the image on your computer and the second parameter is the tag of the sprite. This is used to identify the sprite. After you created the sprite, you can set its position be using `player.setPos(30, 384);`. This will set its position to x = 30 and y = 384. Now you can go into your MainLoop and write player.draw(). This will draw the sprite to the window.
Your code should now look like this:
```java
import net.joshix.jargame.main.JarGame;
import net.joshix.jargame.main.Window;
import net.joshix.jargame.visuals.Sprite;

public class Main() {
   public static void main(String[] args) {
      JarGame.init();

      Window.createWindow("My Own Game", 1920, 1080);
      Sprite player = new Sprite("assets/player.png", "player");
      player.setPos(30, 384);
  
      while(true) {
         Window.drawLine(10, 50, 342, 1043);
         player.draw();
      }
   }
}
```
Now write `player.movePos(1, 0);` in the GameLoop. What happens now?