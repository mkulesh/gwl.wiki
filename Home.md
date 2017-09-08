# How to build and test GWL

Check out this repository:
```
svn co https://github.com/mkulesh/gwl/trunk gwl
cd gwl
```

Ensure that g++ is installed. If not, install it (as root)
```
yum install gcc-c++
```

Go to GWL repository, directory [gwl/source](https://github.com/mkulesh/gwl/tree/master/source). Run `install.sh` in order to unpack third-party stored in directory [gwl/source/thirdparty](https://github.com/mkulesh/gwl/tree/master/source/thirdparty) libraries:
```
cd source
chmod +x install.sh
./install.sh
```

Make the source code:
```
cd source
chmod +x install.sh
./install.sh
```

## Build the command line tools

There are two different options to build GWL: without a graphical plotting program and with this one. To build all third-party libraries and command line tools, do following:
```
make shell
```
After the build is successfully finished, a set of non-graphical executable modules will be created in `gwl/bin` directory. Command line tools use dynamical libraries from `gwl/source/lib` directory. Therefore, this path shall be added to the `LD_LIBRARY_PATH` variable. You can do it ether manually, or just source [gwl/.cshrc](https://github.com/mkulesh/gwl/blob/master/.cshrc) script:
```
cd ..
source .cshrc
```

Go to `gwl/bin` directory and ensure that dynamical libraries are linked:
```
cd bin
ldd gwlCwt
```

There is a quick test that allows to check whether the main modules work correctly. Go to [gwl/solutions/Examples](https://github.com/mkulesh/gwl/tree/master/solutions/Examples) directory and run the test script `exmDelta`
```
cd ../solutions/Examples
chmod +x exmDelta
./exmDelta
```

The script calculates wavelet transform of a delta-functon, but logs that "../../bin/gwlPlot: No such file or directory". It is desired behavior since we have not yet build the graphical plotting program. However, we can plot the newly calculated spectrum using gnuplot:
```
gnuplot -p exmDelta.plt
```

## Build the graphical plotting program
To build the `gwlPlot`, the graphical plotting program, following software shall be installed on your workstation:
* `qt3` and `qt3-devel` packages. To ensure that `qt3` is installed, check the parameters:
```
setenv | grep QT
```
You shall have something like this:
```
QT_QPA_PLATFORMTHEME=qgnomeplatform
QTDIR=/usr/lib64/qt-3.3
QTLIB=/usr/lib64/qt-3.3/lib
QT_IM_MODULE=ibus
QTINC=/usr/lib64/qt-3.3/include
```
* On some systems like Fedora 25, you need to install `redhat-rpm-config` which is required by some of the `qt` switches.

If all these tools are installed, go to [gwl/source](https://github.com/mkulesh/gwl/tree/master/source) and make both `qwt`library and `gwlPlot`
```
make qwtplot
```

Go to [gwl/solutions/Examples](https://github.com/mkulesh/gwl/tree/master/solutions/Examples) directory and run the test script `exmDelta` again
```
cd ../solutions/Examples
./exmDelta
```