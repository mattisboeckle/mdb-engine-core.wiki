To load Textures, the most efficient way is to use the `TextureCache` which stores all loaded Textures so you don't accidentally load Textures multiple times.

**Example:**
```java
Texture texture = TextureCache.getInstance().getTexture(path);
```
The Texture Object stores the OpenGL Texture ID and the width and height of the Image.