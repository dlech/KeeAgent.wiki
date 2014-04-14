## Building KeeAgent in Visual Studio (Windows)

### Prerequisites
* [Mono for Windows](http://www.go-mono.com/mono-downloads/download.html)
    * Once this is installed, add Mono.Posix to the GAC (using the Visual Studio Developer Command Prompt - run as administrator)

            gacutil -i <path-to-mono-install>\lib\mono\4.0\Mono.Posix.dll

    * Restart Visual Studio if needed
* KeePassPluginDevTools

## Building KeeAgent in Xamarin Studio (Linux/Mac)