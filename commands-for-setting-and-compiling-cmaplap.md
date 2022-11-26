```sh
# download cmaplap
git clone https://github.com/nariaki3551/cmaplap.git
cd cmaplap
export CMAPLAP_ROOT=$(pwd)
mkdir -p usr/source

# install cmake (version 3.22.3)
cd $CMAPLAP_ROOT/usr/source/
wget https://github.com/Kitware/CMake/releases/download/v3.22.3/cmake-3.22.3.tar.gz
tar -xf cmake-3.22.3.tar.gz
cd cmake-3.22.3
./bootstrap --prefix=$CMAPLAP_ROOT/usr --parallel=4
make -j 4
make install

# install NTL (version 11.5.1)
cd $CMAPLAP_ROOT/usr/source/
wget https://libntl.org/ntl-11.5.1.tar.gz
tar -xf ntl-11.5.1.tar.gz
cd ntl-11.5.1/src
./configure PREFIX=$CMAPLAP_ROOT/usr
make
make install

# install Eigen (version 3.4.0)
cd $CMAPLAP_ROOT/usr/source/
wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.gz
tar -xf eigen-3.4.0.tar.gz
cd eigen-3.4.0
mkdir build
cd build
$CMAPLAP_ROOT/usr/bin/cmake .. -DCMAKE_INSTALL_PREFIX=$CMAPLAP_ROOT/usr
make install

# make cmaplap
cd $CMAPLAP_ROOT
mkdir build
cd build
$CMAPLAP_ROOT/usr/bin/cmake .. -DCMAKE_CXX_COMPILER=mpicxx
make -j 4
```