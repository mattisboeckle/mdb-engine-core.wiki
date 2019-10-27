This Engine uses [Nuklear](https://github.com/vurtun/nuklear) to create GUIs. The [GUITestElement](https://github.com/MattisDerBock/mdb-engine-core/blob/master/example/gui/GUITestElement.java) in the example package is taken from the [LWJGL Example](https://github.com/LWJGL/lwjgl3/tree/master/modules/samples/src/test/java/org/lwjgl/demo/nuklear).

**Elements:**
- [GUITestElement](https://github.com/MattisDerBock/mdb-engine-core/blob/master/example/gui/GUITestElement.java)
- [GUIDebugElement](https://github.com/MattisDerBock/mdb-engine-core/blob/master/src/main/java/de/mdb/engine/core/gui/elements/GUIDebugElement.java)

### Organization

`GUIElement` is the base class for renderable GUI Elements. To create a custom Element let a class extend `GUIElement`
and implement the `layout(NkContext context)` function.

GUIElements can have different styles set with `GUIElement.setGUIStyle(GUIStyle)`

**Styles:**
- GUIDefaultStyle
- GUIBlueStyle
- GUIDarkStyle
- GUIRedStyle
- GUIWhiteStyle

**Note:** In the future I want to create wrapper classes for the Nuklear functions because writing Elements like this feels clunky.

To render a `GUIElement` add it to a `GUIRenderer` and register the Renderer to the `GUIManager`

**Example:**
```java
GUIRenderer guiRenderer = new GUIRenderer();
GUIManager.registerGUIRenderer(guiRenderer);

GUITestElement element = new GUITestElement();
element.setGUIStyle(new GUIBlueStyle());
guiRenderer.addGUIElement(element);
```

**Note:** You can create custom Styles like [GUIRedStyle](https://github.com/MattisDerBock/mdb-engine-core/blob/master/src/main/java/de/mdb/engine/core/gui/style/GUIRedStyle.java) or modify single colors of already existing styles.

**Modifiable Colors:**
- TEXT
- WINDOW
- HEADER
- BORDER
- BUTTON
- BUTTON_HOVER
- BUTTON_ACTIVE
- TOGGLE
- TOGGLE_HOVER
- TOGGLE_ACTIVE
- SELECT
- SELECT_ACTIVE
- SLIDER
- SLIDER_CURSOR
- SLIDER_CURSOR_HOVER
- SLIDER_CURSOR_ACTIVE
- PROPERTY
- EDIT
- EDIT_CURSOR
- COMBO
- CHART
- CHART_COLOR
- CHAT_COLOR_HIGHLIGHT
- SCROLLBAR
- SCROLLBAR_CURSOR
- SCROLLBAR_CURSOR_HOVER
- SCROLLBAR_CURSOR_ACTIVE
- TAB_HEADER