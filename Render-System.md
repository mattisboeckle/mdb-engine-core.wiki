# Using existing Renderers

To use any Renderer call
```java
GameEngine.registerRenderer(new Renderer());
```
with the specific arguments for that Renderer.

**Note:** This is not yet true for the GUIRenderer.

## FirstPersonRenderer

The `FirstPersonRenderer` takes in a `ShaderProgram`, `FirstPersonCamera` and the initial width and height.
It creates the projection and view Matrix and loads them to the shader every time they are changed.

It also calculates the new projection Matrix if the window size is changed.

## ModelRenderer

The `ModelRenderer` only takes in a `ShaderProgram`. To then render any Model add it to the ModelRenderer by calling `yourModelRenderer.addModel(yourModel)`.

## GUIRenderer




