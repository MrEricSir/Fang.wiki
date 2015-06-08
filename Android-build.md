# These instructions are for OS X only

## Qt Android ARMv7 paths for an OS X build 

([reference](stackoverflow.com/questions/28684647/developing-a-qt-app-for-android-from-the-command-line))

Set the QTDIR and put its /bin in the PATH (in TeamCity format)

    env.QTDIR 	%env.HOME%/Qt5.5.0/5.5/android_armv7
    env.PATH 	%env.PATH%:%env.QTDIR%/bin

Set the following

    export ANDROID_HOME=%env.HOME%/android-sdk-macosx
    export ANDROID_SDK_ROOT=%env.ANDROID_HOME%
    export ANDROID_NDK_ROOT=%env.HOME%/android-ndk-r10e
    export ANDROID_API_VERSION=android-15
    export ANDROID_NDK_PLATFORM=%env.ANDROID_API_VERSION%
    export ANDROID_NDK_HOST=darwin-x86_64
    export ANDROID_NDK_TOOLCHAIN_PREFIX=arm-linux-androideabi
    export ANDROID_NDK_TOOLCHAIN_VERSION=4.8
    export ANDROID_NDK_TOOLS_PREFIX=arm-linux-androideabi
    export NDK_TOOLCHAIN_VERSION=clang


Assume these are pre-set

    export JAVA_HOME=/Path/To/JavaJDK  
    export PATH=$PATH:/Path/To/ApacheANT/bin:$JAVA_HOME/bin 



Build like so:

cd build
qmake -r -spec android-g++ -config release ..
make
make install INSTALL_ROOT=android
androiddeployqt --output android --verbose --input android-libFang.so-deployment-settings.json


TODO: Rename and sign the package