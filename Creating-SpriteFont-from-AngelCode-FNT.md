Myra allows to create SpriteFont in the runtime from AngelCode's BMFont ASCII .fnt.  
Following code archives that:
```c#
  // Load .fnt(which is ordinary text file) into the memory
  string data = File.ReadAsText("myfont.fnt");

  // Create SpriteFont
  SpriteFont font = SpriteFontHelper.LoadFromFnt(data, textureRegion);
```
Where **textureRegion** is TextureRegion object, containing font glyphs.