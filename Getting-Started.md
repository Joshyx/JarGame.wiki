This will be a quick tutorial in how to use [JarGame](https://github.com/Joshyx/JarGame) to make a game.


### Step 1: Setup
Make sure you have downloaded [JarGame](https://github.com/Joshyx/JarGame) and imported it into your project.
Create a Main class with a main() method which will be run at the start of the program.
Now, import net.joshix.jargame.main and write Main.init() at the beginning of your main() method.
This should look like this:

```java
import net.joshix.jargame.main;

public class Main() {
   public static void main(String[] args) {
      Main.init();
   }
}
```
Now, when you run the program, you should see something like this in the console: `JarGame v1.2 loaded succesfully`

### Step 2: Creating a window
To create a window, simply import net.joshix.jargame.screen and call Screen.show(WIDTH, HEIGHT, TITLE) after the Main.init() method.
Screen.show(WIDTH, HEIGHT, TITLE) takes in three parameters:
* WIDTH is the width of your window as an integer
* HEIGHT is the height of your window as an integer
* TITLE is the title of the window, you can just use the name of your game as a String

This should look like this:
```java
import net.joshix.jargame.main;
import net.joshix.jargame.screen;

public class Main() {
   public static void main(String[] args) {
      Main.init();

      Screen.show(1920, 1080, "My Own Game");
   }
}
```
When you now run the program, a window should open with the given width, height and the name of your game