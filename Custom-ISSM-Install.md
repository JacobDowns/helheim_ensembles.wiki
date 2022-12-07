# ISSM Installation
As a prerequisite, you'll need an installation of Matlab on your system that can be run from the command line. After installation you may need to add MATLAB to your path in `.bashrc`. For example:

```
export PATH=$PATH:/usr/local/MATLAB/R2022b/bin
```

After unzipping trunk, add the following to your `.bashrc`. where ISSM_PATH is the full file path to the trunk directory:

```
export ISSM_DIR=<ISSM_PATH>
source $ISSM_DIR/etc/environment.sh
```
Next install external dependencies 

```
cd $ISSM_DIR/externalpackages/petsc
./install-3.16-linux.sh
cd $ISSM_DIR/externalpackages/m1qn3
./install.sh
cd $ISSM_DIR/externalpackages/triangle
./install-linux.sh
```
After running external dependencies, run the following:
```
source $ISSM_DIR/etc/environment.sh 
```

Now you can compile ISSM.
```
cd $ISSM_DIR
autoreconf -ivf 
```

