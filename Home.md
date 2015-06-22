# Links

* [GetFang.com](http://www.GetFang.com)
* [Public Trello board](https://trello.com/b/UaFwWYhd/fang)

# Platforms

* Windows XP or better (optional OpenGL)
* Mac OS X Snow Leopard or better

# Technologies used

* Qt 5.5 beta
 * C++
 * QtQuick 2
 * TidyLib

* QtWebEngine or QtWebView
 * HTML5
 * XHTML
 * Javascript
 * CSS
 * WebSockets

# Build & Release process

This process is automated by TeamCity on [MiniBuilder](http://minibuilder.local:8111/)

## First steps
* Update version (TODO)
* Wipe all files and build clean

## Per-platform steps

* [Mac](https://github.com/MrEricSir/Fang/wiki/Mac-OS-X-Build)
* [Android](https://github.com/MrEricSir/Fang/wiki/Android-build)
* [Windows](https://github.com/MrEricSir/Fang/wiki/Windows-build)
* iOS (TODO)
* Ubuntu (TODO)

## Deployment

Each is platform deployed separately:

    ./deployFile.sh ../../Downloads/Fang-armv7-[version].apk Fang-armv7.apk
    ./deployFile.sh ../../Downloads/Fang-[version].dmg Fang.dmg
    ./deployFile.sh ../../Downloads/Fang-[version].msi Fang.msi

# What gets installed

## Installed files
None (for now).  The exe/app can be copied anywhere.

## Created files

### Windows

* ~\AppData\Local\EricGregory\Fang
* HKEY_CURRENT_USER\Software\EricGregory\Fang

### Mac OS X

* ~/Library/Preferences
 * com.ericgregory.Fang.plist
 * fang.sqlite*

## Build and run all unit tests

    cd test/build
    qmake ..
    make
    make check