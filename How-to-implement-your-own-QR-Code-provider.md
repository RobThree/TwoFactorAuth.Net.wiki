This library comes with three 'built-in' QR-code providers. Some `TwoFactorAuth` constructor overloads accept an [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) argument which lets you specify a built-in or custom QR-code provider. All three built-in providers do a simple HTTP request to retrieve an image using a [`WebClient`](http://msdn2.microsoft.com/en-us/library/tt0f69eh) and implement the [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) interface which is all you need to implement to write your own QR-code provider. 

The default provider is the [`ImageChartsQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/ImageChartsQrCodeProvider.cs) which uses the [image-charts.com drop-in replacement for Google Chart Tools](https://www.image-charts.com/) to render QR-codes. Then we have the [`QrServerQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/QrServerQrCodeProvider.cs) which uses the [goqr.me API](http://goqr.me/api/doc/create-qr-code/) and finally we have the [`QRicketQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/QRicketQrCodeProvider.cs) which uses the [QRickit API](http://qrickit.com/qrickit_apps/qrickit_api.php). All three inherit from a common (abstract) baseclass [`BaseHttpQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/BaseHttpQrCodeProvider.cs) because all three share the same functionality: retrieve an image from a 3rd party over HTTP. All three classes have constructors that allow you to tweak some settings and most, if not all, arguments should speak for themselves. If you're not sure which values are supported, click the links in this paragraph for documentation on the API's that are utilized by these classes. 

If you don't like any of the built-in classes, because you don't want to, or can't, rely on external resources for example, or because you're paranoid about sending the TOTP secret to these 3rd parties (which is useless to them since they miss at least one other factor in the [MFA process](https://en.wikipedia.org/wiki/Multi-factor_authentication)), feel tree to implement your own. The [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) interface couldn't be any simpler. All you need to do is implement 2 methods: 

```c#
byte[] GetQrCodeImage(string text, int size);
string GetMimeType();
```

The `GetMimeType()` method should return the [MIME type](https://en.wikipedia.org/wiki/Internet_media_type) of the image that is returned by our implementation of `GetQrCodeImage(string text, int size)`. In this example it's simply `image/png`. The `GetQrCodeImage()` method is passed two arguments: `text` and `size`. The latter, `size`, is simply the width/height in pixels of the image desired by the caller. The first, `text` is the text that should be encoded in the QR code. An example of such a text would be: 

`otpauth://totp/LABEL:alice@google.com?secret=XANIK3POC23RCRYN&issuer=ISSUER`

All you need to do is return the QR code as binary image data and you're done. All parts of the `text` have been escaped for you (but note: you may need to escape the entire `text` just once more when passing the data to another server as GET-parameter). 

## Demonstration

Let's try implementing our own!

1. Create a class `MyQRProvider.cs`
  ```c#
  using System;

  namespace MyNameSpace
  {
      public class MyQRProvider
      {
      }
  }
  ```

2. Implement the [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) interface: 
  ```c#
  using System;
  using TwoFactorAuthNet.Providers.Qr;
  
  namespace MyNameSpace
  {
      public class MyQRProvider : IQrCodeProvider
      {
      }
  }
  ```

3. To install QrCode.Net, run the following command in the [Package Manager Console](https://docs.nuget.org/docs/start-here/using-the-package-manager-console)

  ```powershell
  PM> Install-Package QrCode.Net
  ```

  > **NOTE**: Explaining the actual process of generating a QR code is far beyond the scope of this document, so for that we'll use [QrCode.Net](https://www.nuget.org/packages/QrCode.Net/) in this example. However, it is up to you to [find a library](https://www.nuget.org/packages?q=qrcode) that suits your needs and demands (or write your own QR code generator if you're up for it!) if you don't like QrCode.Net. 

4. Implement the [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) interface members:

  ```c#
  using Gma.QrCodeNet.Encoding;
  using Gma.QrCodeNet.Encoding.Windows.Render;
  using System.Drawing.Imaging;
  using System.IO;
  using TwoFactorAuthNet.Providers.Qr;

  namespace MyNameSpace
  {
      public class MyQRProvider : IQrCodeProvider
      {
          public string GetMimeType()
          {
              return "image/png";
          }

          public byte[] GetQrCodeImage(string text, int size)
          {
              var encoder = new QrEncoder();
              var qrCode = encoder.Encode(text);

              var renderer = new GraphicsRenderer(new FixedCodeSize(size, QuietZoneModules.Two));
              byte[] result;
              using (var stream = new MemoryStream())
              {
                  renderer.WriteToStream(qrCode.Matrix, ImageFormat.Png, stream);
                  result = stream.ToArray();
              }

              return result;
          }
      }
  }
  ```

  > Note that this library does not require an external 3rd party and the QR code generation is handled by the QrCode.Net library. This way we don't need (outgoing) internet access and the shared secret is only known by you. No more external dependencies, no more unnecessary latencies. 

5. Pass your newly created QR code provider to a TwoFactorAuth constructor overload that accepts an [`IQrCodeProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Qr/IQrCodeProvider.cs) argument. 
  ```c#
  var tfa = new TwoFactorAuth("MyCompany", new MyQRProvider());
  ```
  From here on the `tfa` instance will use your QR code provider. 

## See also:

* [Getting started](https://github.com/RobThree/TwoFactorAuth.Net#getting-started)
* [How to implement your own RNG provider](https://github.com/RobThree/TwoFactorAuth.Net/wiki/How-to-implement-your-own-RNG-provider)