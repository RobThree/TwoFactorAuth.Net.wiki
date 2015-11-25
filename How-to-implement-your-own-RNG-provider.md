This library also comes with three 'built-in' RNG providers ([Random Number Generator](https://en.wikipedia.org/wiki/Random_number_generation)). The RNG provider generates a number of random bytes and returns these bytes as a string. These values are then used to create the secret. By default (no RNG provider specified) TwoFactorAuth.Net will use the [`DefaultRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/DefaultRngProvider.cs). Each of the providers use their own method of generating a random sequence of bytes. The [`DefaultRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/DefaultRngProvider.cs) returns a cryptographically secure sequence of random bytes whereas the [`HashRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/HashRngProvider.cs) and [`PrngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/PrngProvider.cs) return non-cryptographically secure sequences. 

You can easily implement your own RNGProvider by simply implementing the [`IRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/IRngProvider.cs) interface. Some of the 'built-in' RNG providers have some constructor arguments that allow you to 'tweak' some of the settings to use when creating the random bytes such as which hashing algorithm to use. I encourage you to have a look at some of the 'built-in' RNG providers for details and the [`IRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/IRngProvider.cs) interface. 

## Demonstration

Let's try implementing our own!

1. Create a class `MyLCGProvider.cs`

  ```c#
  using System;

  namespace MyNameSpace
  {
      public class MyLCGProvider
      {
      }
  }
  ```
2. Implement the [`IRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/IRngProvider.cs) interface: 

  ```c#
  using System;
  using TwoFactorAuthNet.Providers.Rng;

  namespace MyNameSpace
  {
      public class MyLCGProvider : IRngProvider
      {
      }
  }
  ```
3. Implement the [`IRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/IRngProvider.cs) interface members: 
  ```c#
  using System;
  using TwoFactorAuthNet.Providers.Rng;

  namespace MyNameSpace
  {
      public class MyLCGProvider : IRngProvider
      {
          public bool IsCryptographicallySecure { 
              get { 
                  return false;
              } 
          }

          public byte[] GetRandomBytes(int bytes)
          {
              // https://en.wikipedia.org/wiki/Linear_congruential_generator
              var result = new byte[bytes];
  
              int m = int.MaxValue, a = 2147483629, c = 2147483587;
              unchecked
              {
                  int seed = (int)(DateTime.Now.Ticks & 0xFFFFFFFF);
                  for (int i = 0; i < bytes; i++)
                  {
                      seed = (a * seed + c) % m;
                      result[i] = (byte)(seed & 0xFF);
                  }
              }
          }
      }
  }
  ```
  > **NOTE**: Please note that this RNG is intended as an example. It is **not** cryptographically secure (altough this implementation has a fairly uniform distribution). 

4. Pass your newly created RNG provider to a TwoFactorAuth constructor overload that accepts an [`IRngProvider`](https://github.com/RobThree/TwoFactorAuth.Net/blob/master/TwoFactorAuth.Net/Providers/Rng/IRngProvider.cs) argument.
  
  From here on the `tfa` instance will use your RNG provider. 

## See also:

* [Getting started](https://github.com/RobThree/TwoFactorAuth.Net#getting-started)
* [How to implement your own QR Code provider](https://github.com/RobThree/TwoFactorAuth.Net/wiki/How-to-implement-your-own-QR-Code-provider)