> WIP documentation for future release.

Graphic Engine is an pluggable component (since `0.96.1`) that is responsible for working with image formats and fonts. Both image reading and rendered size measurement is a non-trivial problem that is out of scope of ClosedXML.

# How to specify a graphic engine
**You can keep the default engine (no need to configure anything and ClosedXML should just work) or you can specify a more sophisticated one.**

You can specify a different engine globally or individually for each workbook. Global level is done by through a static `LoadOptions.DefaultGraphicEngine` property
```csharp
// On Windows
LoadOptions.DefaultGraphicEngine = SixLaborsEngine.Instance;

// On linux - parameter specifies the fallback font.
LoadOptions.DefaultGraphicEngine = new SixLaborsEngine("DejaVu Sans"); 

// All workbooks created after setting of the engine will use the specified engine.
using var workbook = new XLWorkbook();
```

If you need to specify an engine on per-workbook basis, use the `LoadOptions.GraphicEngine` property

```csharp
// Only workbooks created with the options will use the engine
var loadOptions = new LoadOptions { GraphicEngine = SixLaborsEngine.Instance };
using var workbook = new XLWorkbook(loadOptions);
```

Workbook will use the best engine in the following order:
* `LoadOptions.GraphicEngine` - if user specified a specific engine just for the workbook, use that.
* `LoadOptions.DefaultGraphicsEngine` - is user specified default engine for all new workbooks, use that.
* `DefaultGraphicEngine.External` - if we are running on Windows, try to use default engine with a calibri font.
* `DefaultGraphicEngine.Embedded` - if we can't even find calibri font, just use default engine with embedded metrics for Noto Sans Display font.

# What engine to use
It might be confusing what to use. Generally speaking, SixLabors engine is the easiest way to go with most functionality and least hassle (**make sure the fallback font is present on the machine**). Keep the default engine, if
* size of a binary is a problem (Blazor)
* your use case doesn't use `AdjustToContent` much or you use mostly Calibri font.

# SixLabors engine
SixLabors engine uses the ImageSharp library and Font library developed by the SixLabors. It can read png, jpg, gif, bmp, tiff and emf image formats.
You can install the engine by adding a `ClosedXML.SixLabors` nuget package and by setting the `LoadOptions.DefaultGraphicsEngine` property.
Note that the default instance uses "Microsoft Sans Serif" as a fallback font, if workbook tries to render something a missing font. The font is unlikely to be found on non-Windows systems. You might need to create an engine with a font that can be found in the `SystemFonts` collection.
```csharp
// On linux, we can't rely on installed fonts, we must specify the fallback font that is actually present.
LoadOptions.DefaultGraphicsEngine = new SixLaborsEngine("Tahoma"); // If there is a Tahoma font installed
```

Although the `SixLabors.Fonts` library is very good, but lacks some features, like ClearType rendering technology that is used by Excel (and Windows in general). That can lead to different size of a text as rendered by Excel compared to the size reported by the `SixLabors.Fonts`.
![Excel-vs-SixLabors](https://user-images.githubusercontent.com/7634052/193482419-8746e079-0375-46ef-9595-4057debcd810.png)

# Default engine
The core ClosedXML package has a **simple** graphic engine that can read png, jpg (both JFIF and EXIF) and EMF files. There are two flavors that use a different font:
* External - loads font from external source (%SystemRoot%/Fonts/calibri.ttf). This engine is the default one because Calibri is the default font for Excel, but probably won't work on non-windows encironments (unles syou copy font and set environment variables). Fonts are a copyrighted material and the selected font has Open Font License license and has dimensions similar to the Excel default Calibri font.
* Embedded - uses an font metrics from a resource embedded in the dll. It uses a Noto Sans Display font layout to determine size of rendered text. 

Default engine should be sufficient for common tasks, but it has significant limitations:
* If the workbook contains an image in a different format, the picture load function will throw an exception. Example: Trying to load a workbook with an embedded BMP file will throw an exception.
* The font is used for **all** text, just scaled by the font size. That can easily lead to incorrectly calculated text widths for features like `AdjustToContent`. Example: Using a A column with a text using a monospace font will lead to a text that can be only partially visible in the Excel or replaced by `#` signs for numbers/dates.

# Questions
## No System.Drawing.Common engine?
Since [NET6](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/6.0/system-drawing-common-windows-only), the System.Drawing.Common only works on Windows. It throws a runtime exceptions on other platforms. It also uses unmanaged resources and is overall just troublesome choice.

## Why doesn't ClosedXml just depends on SixLabors directly?
Two reasons:
1. I would like to keep ClosedXml reasonably dependency free.
2. No clear winner I am happy with:
* `System.Drawing.Common` is dead and broken on non-Windows environments
* `SkiaSharp` is a native binary (no Blazor for sure), with all trouble that comes with it 
* `SixLabors.ImageSharp` and `SixLabors.Fonts` - a package that changed license 4 times in 3 years (Apache 2.0, AGPL, Six Labors Split License) and a preview package with a dynamic development

We would like to avoid this "replace complex dependency" situation in few years, so a pluggable component with a basic default engine that is probably the best.