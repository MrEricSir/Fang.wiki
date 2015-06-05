# Platforms

* Windows XP or better (optional OpenGL)
* Mac OS X Snow Leopard or better

# Technologies used

* Qt 5.5 beta
 * C++
 * QtQuick 2

* QtWebEngine or QtWebView
 * HTML
 * Javascript
 * CSS
 * WebSockets

# Build & Release process

Eventually this will be automated.  For now:

## First steps
* Update version (TODO)
* Wipe all files and build clean in Release mode

## Per-platform steps

### Windows

TODO

### Mac

* Run macDeploy.sh from the build folder to insert all dependencies into the app bundle

TODO: 32/64 bit combined binary

TODO: Sign binary


### Ubuntu

TODO

## Android

TODO

# What gets installed

## Installed files
None (for now).  The exe/app can be copied anywhere.

## Created files

### Windows

* ~\AppData\Local\EricSoft\Fang
* HKEY_CURRENT_USER\Software\EricSoft\Fang

### Mac OS X

* ~/Library/Preferences
 * com.ericsoft.Fang.plist
 * fang.sqlite*

## Build and run all unit tests

    cd test/build
    qmake ..
    make
    make check