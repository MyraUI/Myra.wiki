### Overview
This guide will demonstrate how to load a custom UI stylesheet using the [LibGDX](https://github.com/libgdx/libgdx) default stylesheet.

That process is rather complicated, because such stylesheet consists of following essential components: stylesheet file, spritesheet file, underlying image file and fonts(every one consisting from font desription file and underlying image).
In this guide we'll have one underlying image, containing both UI and font glyphs:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Myra.Samples/Resources/uiskin.png)

That is common practice and good solution performance-wise. As the renderer wouldn't need to switch beetween textures when drawing the UI.

### Assets Storage
We are going to store our resources as ordinary .NET resources:
https://github.com/rds1983/Myra/tree/master/Myra.Samples/Resources

Every file there is added to the project with Build Action set to 'Embedded Resource'.
Then the following code is used to load it:
```c#
private const string Prefix = "Myra.Samples.Resources.";

private static string GetStringResource(string name)
{
	var assembly = typeof(CustomUIStylesheetSample).GetTypeInfo().Assembly;

	// Once you figure out the name, pass it in as the argument here.
	string s;
	using (var stream = assembly.GetManifestResourceStream(Prefix + name))
	{
		using (var reader = new StreamReader(stream))
		{
			s = reader.ReadToEnd();
		}
	}
	return s;
}

private static Stream GetBinaryResourceStream(string name)
{
	var assembly = typeof(CustomUIStylesheetSample).GetTypeInfo().Assembly;

	// Once you figure out the name, pass it in as the argument here.
	var stream = assembly.GetManifestResourceStream(Prefix + name);

	return stream;
}
```
The code is quite intuitive. There are two methods: GetStringResource for retrieving text resources in form of string and GetBinaryResourceStream - for binary resources. If you have problem with method GetTypeInfo, make sure namespace `System.Reflection` is used.

_**Note**. Of course, such approach for the assets storage is not mandatory for the loading of a custom UI stylesheet. You're free to use any approach. Such as passing image through the Content Pipeline. And simply loading other files as files._

### Loading Underlying Image
```c#
// First step - load underlying image(s)
var pngReader = new PngReader();

Texture2D underlyingImage;
using (var stream = GetBinaryResourceStream("uiskin.png"))
{
	underlyingImage = pngReader.Read(stream, MyraEnvironment.GraphicsDevice);
}

// Making it alpha-premultiplied
underlyingImage.PremultiplyAlpha();
```
We are using MonoGame's PngReader to load the underlying image. It has great advantage over Texture2D.FromStream as the last one is platform dependent and gives different results depending on the platform. Of course, you're free to use any approach for the image loading. But one thing must be done - Myra should be feed alpha-premultiplied image. 
Check this article if you dont know what premultiplied alpha is: https://en.wikipedia.org/wiki/Alpha_compositing

In our code we're calling special Myra extension method PremultiplyAlpha that does the job.

### Load Sprite Sheet
```c#
// Second step - load sprite sheet
var data = GetStringResource("uiskin.atlas");
var spriteSheet = SpriteSheet.LoadLibGDX(data, s => underlyingImage);
```

Only thing that could confuse in that code is `s => underlyingImage`. It is lambda returning the Texture2D by filename.
As a stylesheet can have more than one underlying image. However we have only one. Therefore always returning our previously loaded `underlyingImage`.

### Load Font
```c#
// Retrieve sprite with font
var fontSprite = spriteSheet.Drawables["default"];

// Third step - create bitmap font(s)
data = GetStringResource("default.fnt");
var font = BitmapFont.CreateFromFNT(data, fontSprite.TextureRegion);
```
As it had been said previous - our font glyphs are sprite on the previously loaded spritesheet.
So we're retrieving that sprite and feeding it to BitmapFont.CreateFromFNT as the font underlying image.

### Load Stylesheet
```c#
// Final step - load UI style sheet
data = GetStringResource("uiskin.json");
var stylesheet = Stylesheet.CreateFromSource(data, s => font, s =>
{
	ImageDrawable result;
	if (!spriteSheet.Drawables.TryGetValue(s, out result))
	{
		throw new Exception(string.Format("Could not find default drawable '{0}'", s));
	}
	return result;
});
```

2nd parameter of Stylesheet.CreateFromSource is the lambda returning font by its name. We're using only one font and therefore always returning it.

3rd parameter is the lambda returning Drawable by name. We retrieve it from our spritesheet. And throw exception to make sure all we're not using names that are not backed by Drawables.

### Setting Loaded Stylesheet as Default
```c#
// Set new style sheet as default
DefaultAssets.UIStylesheet = stylesheet;
```

It's important to notice that new style will be applied only to widgets created after the execution of above code.
Therefore it's best to place the stylesheet loading before the actual game starts(i.e. at LoadContent).

### Sample
Complete sample is available here: https://github.com/rds1983/Myra/blob/master/Myra.Samples/CustomUIStylesheetSample.cs

It produces following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/CustomUIStylesheetSample_21_02_2017.png)



