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

Now you can compile ISSM by running each of the following commands. 
```
cd $ISSM_DIR
autoreconf -ivf 
./configure \
	--prefix=${ISSM_DIR} \
	--with-numthreads=4 \
	--with-matlab-dir="/usr/local/MATLAB/R2022b/" \
	--with-fortran-lib="-L/usr/lib64/ -lgfortran" \
	--with-mpi-include="${ISSM_DIR}/externalpackages/petsc/install/include" \
	--with-mpi-libflags="-L${ISSM_DIR}/externalpackages/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
	--with-metis-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-parmetis-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-blas-lapack-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-scalapack-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-mumps-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-petsc-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-triangle-dir="${ISSM_DIR}/externalpackages/triangle/install" \
	--with-m1qn3-dir="${ISSM_DIR}/externalpackages/m1qn3/install"
make -j4
make install -j4
```

