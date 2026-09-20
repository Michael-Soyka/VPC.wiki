**Moon Project Creator** (short. MPC and *originaly Valve Project Creator*) is a build system that generates Visual Studio/Xcode projects and [Unix Makefiles](https://en.wikipedia.org/wiki/Make_(software)) for the Source SDK. If you are already familiar with [CMake](https://en.wikipedia.org/wiki/CMake) or [Ninja](https://en.wikipedia.org/wiki/Ninja_(build_system)), this is kinda the same thing.

For more information about building the Source SDK, see [Source SDK 2013](https://developer.valvesoftware.com/wiki/Source_SDK_2013). To learn more about editing VPC scripts, visit [Editing VPC scripts](https://developer.valvesoftware.com/wiki/Editing_VPC_scripts).

## How to use

Valve Project Creator is a command-line tool, so you'll have to use the command-prompt window.

An example for a command using the command prompt:

```text
C:\Users\someguy\Desktop\source-sdk-2013\mp\src\devtools\bin>mpc /h
```

This will print out the help information seen below.

Another example:

```text
C:\Users\someguy\Desktop\source-sdk-2013\mp\src\devtools\bin>mpc +shaders /hl2mp
```

This command will create the project file(s) for the `shaders` project group for the Source 2013 Multiplayer branch.