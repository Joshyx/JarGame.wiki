This will be a quick tutorial in how to use JarGame to make a game.


### Step 1: Setup
Make sure you have downloaded JarGame and imported it into your project.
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