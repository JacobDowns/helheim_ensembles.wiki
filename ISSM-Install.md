Welcome to the helheim_ensembles wiki!

svn --username anon --password anon checkout https://issm.ess.uci.edu/svn/issm/issm/trunk

```
 ./configure
 	--prefix=${ISSM_DIR} \
 	--with-numthreads=2 \
 	--with-matlab-dir="/usr/local/MATLAB/R2022b/" \
 	--with-fortran-lib="-L/usr/lib64/ -lgfortran"
 	--with-mpi-include="${ISSM_DIR}/externalpackages/petsc/install/include" \
	--with-mpi-libflags="-L${ISSM_DIR}/externalpackages/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
 	--with-metis-dir="${ISSM_DIR}/externalpackages/petsc/install" \
 	--with-parmetis-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-blas-lapack-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-scalapack-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-mumps-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-petsc-dir="${ISSM_DIR}/externalpackages/petsc/install" \
	--with-triangle-dir="${ISSM_DIR}/externalpackages/triangle/install" 	
        --with-m1qn3-dir="${ISSM_DIR}/externalpackages/m1qn3/install"
```