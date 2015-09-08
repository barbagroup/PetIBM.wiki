#### Dependencies

Ensure that the following dependencies are installed before compiling PetIBM:

* GNU C++ Compiler(`g++`) version 4.6 or above
* [PETSc](http://www.mcs.anl.gov/petsc/) version 3.5.0 or above

PetIBM has been tested and run on Ubuntu 14.10 and Mac OS X 10.8.

---

#### GNU C++ Compiler (`g++`)

On Ubuntu, install `g++` using the following command:

    > sudo apt-get install g++

Check the version of G++ installed:

    > g++ --version

Other development and version control tools can be installed by following the instructions under Step 1 in the
[CompilingEasyHowTo](https://help.ubuntu.com/community/CompilingEasyHowTo) page on the Ubuntu Community Help Wiki.
Software developers will find it useful to install all of them.

`g++` can be installed on Mac OS X by installing XCode through the App Store.

---

#### Get PETSc

Install PETSc-3.5.2 in debugging mode and/or optimized mode. The debug mode is recommended during development, while the optimized mode should be used for production runs.

Get and unpack PETSc:

    > cd $HOME/sfw
    > mkdir -p petsc/3.5.2
    > wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.5.2.tar.gz
    > tar -xvf petsc-lite-3.5.2.tar.gz -C petsc/3.5.2 --strip-components=1
    > cd petsc/3.5.2

Configure and build an debugging version of PETSc:

    > export PETSC_DIR=$HOME/sfw/petsc/3.5.2
    > export PETSC_ARCH=linux-dbg
    > ./configure --PETSC_ARCH=$PETSC_ARCH \
                  --download-fblaslapack \
                  --download-mpich
    > make all
    > make test

Configure and build an optimized version of PETSc:

    > export PETSC_DIR=$HOME/sfw/petsc/3.5.2
    > export PETSC_ARCH=linux-opt
    > ./configure --PETSC_ARCH=$PETSC_ARCH \
                  --with-debugging=0 \
                  --COPTFLAGS=-O3 --CXXOPTFLAGS=-O3 --FOPTFLAGS=-O3 \
                  --download-fblaslapack \
                  --download-mpich
    > make all
    > make test

When running the code on an external cluster, make sure that you compile PETSc with the MPI that has been configured to work with the cluster. Hence, **do not use the `--download-mpich` flag**, but instead point to the folder with the MPI compilers and executables using the `--with-mpi-dir` flag. If BLAS and LAPACK are already installed in the system, you can point to the libraries using the `--with-blas-lib` and `--with-lapack-lib` flags.

[Detailed instructions](http://www.mcs.anl.gov/petsc/documentation/installation.html) with more options to customize your installation can be found on the PETSc website. Run `./configure --help` in the PETSc root directory to list all the available configure flags.

The PETSc Users Manual and the Manual Pages can be found on their
[documentation page](http://www.mcs.anl.gov/petsc/documentation/index.html).

---

#### Get PetIBM

Create a local copy of the PetIBM repository:

    > cd $HOME/sfw
    > mkdir petibm && cd petibm
    > git clone https://github.com/barbagroup/PetIBM.git
    > export PETIBM_DIR=$HOME/sfw/petibm/PetIBM

You can set the environment variable `PETIBM_DIR` to your `$HOME/.bashrc` or `$HOME/.bash_profile` files by adding the line:

    > export PETIBM_DIR=$HOME/sfw/petibm/PetIBM

and restart you terminal or source the file:

    > source $HOME/.bashrc

Note: if you are using C shell, use the `setenv` command instead of `export`.


Configure and build PetIBM using the optimized PETSc build:

    > export PETSC_DIR=$HOME/sfw/petsc/3.5.2
    > export PETSC_ARCH=linux-opt
    > mkdir petibm-linux-opt && cd petibm-linux-opt
    > $PETIBM_DIR/configure --prefix=$HOME/sfw/petibm/petibm-linux-opt \
                            CC=$PETSC_DIR/$PETSC_ARCH/bin/mpicc \
                            CXX=$PETSC_DIR/$PETSC_ARCH/bin/mpicxx \
                            CXXFLAGS="-std=c++0x"
    > make all
    > make check
    > make install

You may also want to build a debugging version:

    > export PETSC_DIR=$HOME/sfw/petsc/3.5.2
    > export PETSC_ARCH=linux-dbg
    > mkdir petibm-linux-dbg && cd petibm-linux-dbg
    > $PETIBM_DIR/configure --prefix=$HOME/sfw/petibm/petibm-linux-dbg \
                            CC=$PETSC_DIR/$PETSC_ARCH/bin/mpicc \
                            CXX=$PETSC_DIR/$PETSC_ARCH/bin/mpicxx \
                            CXXFLAGS="-std=c++0x"
    > make all
    > make check
    > make install


## Contact

Please e-mail [Olivier Mesnard](mailto:mesnardo@gwu.edu), [Anush Krishnan](mailto:k.anush@gmail.com) if you have any questions, suggestions or feedback.

To report bugs, please use the GitHub issue tracking system.
We are also open to pull-requests.
