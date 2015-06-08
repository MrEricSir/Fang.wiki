## Prerequisites

Assume QTDIR is set and $QTDIR is appended to the PATH

## Basics:

    cd build
    qmake -config release ..
    make
    ../macDeploy.sh


macDeploy.sh inserts/corrects all dependencies in app bundle

TODO: 

* 32/64 bit combined binary
* Sign binary