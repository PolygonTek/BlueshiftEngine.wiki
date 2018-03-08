You can build Blueshift Engine runtime libraries. But Blueshift Editor is **not** open source yet.

**Please note**: Building from source code is intended for users who want to use/test new features or customize the C++ source code. For most users, we recommend the [binary releases](https://github.com/PolygonTek/BlueshiftEngine/releases).

## Prerequisite

* [CMake](https://cmake.org/download/)
* [MS Visual Studio 2017](https://www.visualstudio.com/downloads/) to build engine for Windows version
* [Android Studio](https://developer.android.com/studio/index.html) to build engine for Android version
* [Xcode](https://developer.apple.com/xcode/) to build engine for macOS or iOS version

## Clone the repository (for all platforms)

Before we can build the engine, we need to clone the repository recursively.
 
```
git clone --recursive https://github.com/PolygonTek/BlueshiftEngine.git
```

## Windows (64 bit)

 * Run `Build\Build-Win64.bat` to build engine from the sources.

## macOS

 * Run `Build/Build-macOS.command` to build engine for macOS from the sources.

## iOS

 * Run `Build/Build-iOS.command` to build engine for iOS from the sources.

## Android

 * Run `Build/Build-Android.bat` or `Build/Build-Android.command` to build engine for Android from the sources.
  