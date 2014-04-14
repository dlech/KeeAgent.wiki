## Building KeeAgent in Visual Studio (Windows)

### Prerequisites
* [Mono for Windows](http://www.go-mono.com/mono-downloads/download.html)
    * Once this is installed, add Mono.Posix to the GAC (using the Visual Studio Developer Command Prompt - run as administrator)

            gacutil -i <path-to-mono-install>\lib\mono\4.0\Mono.Posix.dll

    * Restart Visual Studio if needed
* KeePassPluginDevTools

### Setting up the KeeAgent solution in Visual Studio

#### Create Local.proj file

#### Setup Debug Properties

These are not saved in KeeAgent.csproj, so you have to manually set them up.
* Open the project properties for the KeeAgent project.
* On the *Debug* tab, in the *Start Action* section, select *Start external program:* and enter `<path-to-project>/bin/Debug/KeePass.exe`, where *<path-to-project>* is the actual path on your machine.

   If you have not tried to build the project yet, then you will get an error that the program does not exist. Ignore the error.
* Then in the *Start Options* section, set *Command line arguments to `--debug --pw:test Test.kdbx`.
* Do the same for the *Release* and *ReleasePlgx* configurations, substituting the configuration name for *Debug* in `bin/Debug/KeePass.exe`.

    Also leave out the `--debug` command line argument for these configurations.

## Building KeeAgent in Xamarin Studio (Linux/Mac)