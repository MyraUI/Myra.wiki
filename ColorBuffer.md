[ColorBuffer](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/ColorBuffer.cs) is utility class, allowing to load 32-bit RGBA images in JPG, PNG, BMP, TGA, PSD and GIF formats. 

Unlike Texture2D.FromStream, which loads images to the video memory, ColorBuffer.FromStream loads them into the ordinary memory. That allows to preprocess images, before sending them to the video memory.
Also ColorBuffer provides basic preprocessing.

I.e. following code loads a JPG image into memory, premultiplies alpha in it and finally creates Texture2D:
  ```c# 
  // Load image into memory
  ColorBuffer colorBuffer;
  using(var stream = File.OpenRead("image.jpg"))
  {
    colorBuffer = ColorBuffer.FromStream(stream);
  }
   
  // Premultiply alpha
  colorBuffer.Process(true);

  // Create Texture2D
  Texture2D texture = colorBuffer.CreateTexture2D();
  ```

ColorBuffer uses [StbSharp](https://github.com/rds1983/StbSharp) internally.