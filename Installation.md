# Using the build script

Installation is similar to the one used in the VOTCA-CSG project (see [here](https://github.com/votca/csg/wiki/Installing)). In addition to `tools` and `csg` you will need to install `kmc`, `moo`, and `ctp` modules. Ideally the following bash script should do the job for you:

```
prefix=~/votca
mkdir -p ${prefix}/src
cd ${prefix}/src
wget https://raw.githubusercontent.com/votca/buildutil/master/build.sh
chmod +x build.sh
./build.sh --prefix ${prefix} --dev tools csg kmc moo ctp ctp-tutorials ctp-manual
```

If this does not work, please check the VOTCA-CSG [installation page](https://github.com/votca/csg/wiki/Installing) for required dependencies and workarounds.

# Running the program

To run the program, source the VOTCARC file, i.e. in bash
```
source ~/votca/bin/VOTCARC.bash
```
In csh
```
source ~/votca/bin/VOTCARC.csh
```

# Dependencies
The following packages should be installed (Ubuntu)
```
git cmake g++ libboost-program-options-dev libboost-serialization-dev libboost-filesystem-dev libboost-timer-dev
libexpat-dev libfftw3-dev libgsl0-dev gromacs-dev libsqlite3-dev txt2tags
```

# Compiling the manual
To compile the manual you will need additionally (Ubuntu)
```
xfig inkscape gsfonts-X11 ghostscript texlive texlive-latex-extra texlive-humanities
```

To get the pdf file, source the VOTCARC file and run `make` in the `ctp-manual` folder.