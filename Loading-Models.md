To load Models you need to use the `OBJLoader`

**Example:**
```java
Model model = OBJLoader.loadModel(OBJ_FILE_PATH, TEXTURE_FILES_PATH, ASSIMP_FLAGS);
```

**ASSIMP_FLAGS** start with `Assimp.aiProcess_`.

You can add multiple flags by separating them with `|`.

**Note:** Models can be rendered by adding them to a ModelRenderer