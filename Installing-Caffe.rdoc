=== Instalar dependências 

TODO: Checar se o --no-install-recommends é necessário.

 sudo apt-get install --no-install-recommends \
 build-essential \
 cmake \
 git \
 libgoogle-glog-dev \
 libgtest-dev \
 libiomp-dev \
 libleveldb-dev \
 liblmdb-dev \
 libopencv-dev \
 libopenmpi-dev \
 libsnappy-dev \
 libprotobuf-dev \
 openmpi-bin \
 openmpi-doc \
 protobuf-compiler \
 python-dev \
 python-pip libgflags-dev libgoogle-glog-dev liblmdb-dev

=== Instalar o OpenBLAS 
 wget "https://sourceforge.net/projects/openblas/files/v0.3.0/OpenBLAS%200.3.0%20version.tar.gz/download" -O openblas-0.3.0.tar.gz
 tar -vzxf openblas-0.3.0.tar.gz
 cd xianyi-OpenBLAS-939452e/
 make
 sudo make install


=== 22.3) Compilar a Caffe

Obs: o parâmetro  DCUDA_ARCH_BIN="XX" informa a arquitetura utilizada pela GPU

 cd $CARMEN_HOME/sharedlib/ENet/caffe-enet
 mkdir build && cd build
 cmake -DBLAS=open -DCUDA_ARCH_NAME=Manual -DCUDA_ARCH_BIN="50" -DCUDA_ARCH_PTX="" .. $ make all -j 20 && make pycaffe

=== 22.4) Inserir no .bashrc:

 #Caffe ENet
 export CAFFE_ENET_HOME=$CARMEN_HOME/sharedlib/ENet/caffe-enet
 export CAFFE_HOME=$CAFFE_ENET_HOME
 export PYTHONPATH=$CAFFE_ENET_HOME/python
 export LD_LIBRARY_PATH=$CAFFE_ENET_HOME/build/lib:$LD_LIBRARY_PATH

=== 22.5) - Verificar se existe a pasta/arquivo:
  $CAFFE_ENET_HOME/include/caffe/proto/caffe.pb.h. 

se nao existir, siga os passos abaixo.

 cd $CAFFE_ENET_HOME
 protoc src/caffe/proto/caffe.proto --cpp_out=.
 mkdir include/caffe/proto
 mv src/caffe/proto/caffe.pb.h include/caffe/proto/
