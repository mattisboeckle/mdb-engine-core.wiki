# Getting started

## Setting up a simple example

Create a class which implements the `IGameLogic` interface
```java
public class SimpleExample implements IGameLogic
```

This class needs the main function, in which you can create the GameEngine and then start it.

### Methods
It will be forced to implement the methods **init**, **input**, **update**, **render** and **cleanup**.
These will be called by the Engine at the appropriate Time.

**init** is used to initialize everything your Game needs.

**input** can be used to check for input independently from the Event System.

**update** should be used to update values in the shader or for movement.

**render** should be used to update values which are used in rendering (for Example loading lights).

**cleanup** gets called at when the Window is closed and should, well, clean up.

### Example
The creation of the GameEngine takes in the Title, Width and Height for a Window as its first three parameters, the fourth one is if vSync should be enabled and the last one is a class which implements `IGameLogic`.

Example:
```java
public static void main(String[] args) {
		GameEngine engine = new GameEngine("SimpleExample", 1280, 860, true, new SimpleExample());
		engine.start();
}
```

With this you should get a Window with black background and the given title, width and height.

### Full Code

[SimpleExample](https://github.com/MattisDerBock/mdb-engine-core/blob/master/example/examples/SimpleExample.java)

## Using the GameEngine class

The `GameEngine` class is the core part of this project. It mainly handles the Game loop.

You can access the main Display by calling `GameEngine.getDisplay()`.

The GameEngine creates the MasterRenderer and you can manipulate the background Color by calling `GameEngine.setClearColor(float/Vector4f)`.

You can also add your own custom Renderers by calling `GameEngine.registerRenderer(Renderer)`.

**Note:** This is not the case for GUIRenderers, they have to be registered through `GUIManager.registerGUIRenderer(GUIRenderer)` and will automatically render that way.

## Using the Logger

This Engine contains a custom logging system which you can access by calling **Debug**.
Debug contains these logging Levels in descending severity: **severe**, **warning**, **info**, **config**, **fine**, **finer** and **finest**.

**Example:** 
```java
Debug.severe("Error");
Debug.warning("Warning");
Debug.info("Info");
```

**Note:** You can pass in an Exception to any of the Levels to automatically print the Stacktrace.

## Getting basic Input

You can access some basic Input without using the Event System by using the `Input` class.
With it you can check if a button is currently pressed (`Input.isKeyDown(KEY_CODE)`) with these [Key Codes](https://www.glfw.org/docs/latest/group__keys.html).

The current Mouse Position and Mouse Buttons are accessible as well.
`Input.getMousePosition()` and `Input.isMouseButtonDown(BUTTON_CODE)` with these [Button Codes](https://www.glfw.org/docs/latest/group__buttons.html)

For anything other than that you will need to use the Event System.
