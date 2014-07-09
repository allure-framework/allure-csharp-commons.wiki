# AllureResultsUtils

There is only one public method in this class, **byte[] TakeScreenshot()**, the result of this method is meant to be used to create **MakeAttachmentEvent**.

Example:

```csharp
    var evt = new MakeAttachmentEvent(AllureResultsUtils.TakeScreenShot(), "Screenshot", "image/png");
```