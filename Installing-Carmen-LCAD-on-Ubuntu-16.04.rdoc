=== Atualizar o apt: 
  sudo apt-get update 

=== Instalar o git, gimp, meld e vim: 
  sudo apt-get install git

=== Baixar o Carmen e a MAE pelo git (faça o download enquanto segue os próximos passos): 
  git clone https://github.com/LCAD-UFES/carmen_lcad 
  git clone https://github.com/LCAD-UFES/MAE.git

=== Instalar as bibliotecas/pacotes abaixo abaixo
  sudo apt-get install swig \
 libgtk2.0-dev \
 qt-sdk \
 libimlib2 libimlib2-dev \
 imagemagick libmagick++-dev \
 libwrap0 libwrap0-dev tcpd \
 libncurses5 libncurses5-dev \
 libgsl2 libgsl2:i386 \
 libdc1394-22 libdc1394-22-dev libdc1394-utils \
 cmake \
 libgtkglext1 libgtkglext1-dev \
 libgtkglextmm-x11-1.2-0v5:i386 libgtkglextmm-x11-1.2-0v5 \
 libglade2-0 libglade2-dev \
 freeglut3 freeglut3-dev \
 libcurl3 libcurl3-nss libcurl4-nss-dev \
 libglew1.5 libglew1.5-dev libglewmx1.5 libglewmx1.5-dev libglew-dev \
 libkml-dev \
 liburiparser1 liburiparser-dev \
 libusb-1.0-0 libusb-1.0-0-dev libusb-dev \
 libxi-dev libxi6 \
 libxmu-dev libxmu6 \
 build-essential libforms-dev \
 byacc \
 flex \
 doxygen \
 libespeak-dev libfftw3-dev build-essential cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev libgstreamer-plugins-base1.0-dev gimp meld vim eclipse-cdt python-numpy python-dev python-pip python-wheel python3-numpy python3-dev python3-pip python3-wheel g++ cmake cmake-gui doxygen mpi-default-dev openmpi-bin openmpi-common libusb-1.0-0-dev libqhull* libusb-dev libgtest-dev git-core freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev  libflann1.8 libboost1.58-all-dev libeigen3-dev libboost-all-dev libflann-dev libvtk5-dev cmake-qt-gui libproj-dev cmake libsuitesparse-dev libqt4-dev qt4-qmake make g++ freeglut3-dev byacc libforms-dev libtiff5-dev doxygen tcsh flex libdc1394-22-dev wget linux-headers-`uname -r` kmod libraw1394-11 libgtkmm-2.4-dev libglademm-2.4-dev libgtkglextmm-x11-1.2-dev libusb-1.0-0 libudev-dev

=== Se o computador possui placa NVIDIA, siga os passos listados em https://github.com/LCAD-UFES/carmen_lcad/wiki/Installing-CUDA.

=== Instalação da OpenCV 3.1: 

 wget https://github.com/opencv/opencv/archive/3.1.0.tar.gz -O opencv_3.1.0.tar.gz
 tar -zxvf opencv_3.1.0.tar.gz
 cd opencv_3.1.0
 mkdir build
 cd build
 cmake -D BUILD_TIFF=ON -D WITH_CUDA=OFF -D ENABLE_AVX=OFF -D WITH_OPENGL=OFF -D WITH_OPENCL=OFF -D WITH_IPP=OFF -D  WITH_TBB=ON -D WITH_EIGEN=OFF -D WITH_V4L=OFF -D WITH_VTK=OFF -D BUILD_TESTS=OFF -D  BUILD_PERF_TESTS=OFF -D CMAKE_BUILD_TYPE=RELEASE ..
 make -j8
 sudo make install

NA compilação pode aparecer o erro de "Hdf5 nÃo encontrado", para resolver, edit o arquivo common.cmake (no diretório ../opencv/modules/python) e , (logo abaixo da linha set(PYTHON_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../"), insira as seguintes linhas:

  find_package(HDF5)
  include_directories(${HDF5_INCLUDE_DIRS})
  recrie a pasta build e compile novamente

=== Instalação da bullet, da FANN, e do Kvaser SDK

  wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/bullet/bullet-2.78-r2387.tgz
  wget http://downloads.sourceforge.net/project/fann/fann/2.2.0/FANN-2.2.0-Source.tar.gz
  wget "https://www.kvaser.com/downloads-kvaser/?utm_source=software&utm_ean=7330130980754&utm_status=V5.22.392" -O linuxcan.tar.gz

NOTA: O PROCEDIMENTO ANTERIOR PARA BAIXAR A LINUXCAN.TAR.GZ ERA IR NO SITE "https://www.kvaser.com/downloads-kvaser/", IR NA OPÇÃO "Kvaser LINUX Driver and SDK", CLICAR EM "older versions", E FINALMENTE EM V5.22.392. O DOWNLOAD USANDO WGET ESTÁ EM TESTE. POR FAVOR, REPORTE SE A INSTALAÇÃO DA LINUXCAN NÃO FUNCIONAR NA SUA MÁQUINA.

 tar -xvf bullet-2.78-r2387.tgz
 tar -xvf linuxcan.tar.gz
 tar -xvf FANN-2.2.0-Source.tar.gz

 cd bullet-2.78
 ./configure
 make
 sudo make install

 cd .. 
 cd linuxcan
 make
 sudo make install 

 cd ..
 cd FANN-2.2.0-Source 
 mkdir build
 cd build
 cmake ..
 make
 sudo make install

=== Intalar a versao 2.11 do flycapture (FALHOU NO DOCKER)

 git clone https://github.com/RhobanDeps/flycapture.git
 cd flycapture
 sudo sh install_flycapture.sh

Depois de instalar as dependências adicionar a linha abaixo no arquivo /etc/modules (PRECISA?):

 raw1394 

=== Instalação do VTK

 wget http://www.vtk.org/files/release/7.1/VTK-7.1.0.tar.gz
 tar -xf VTK-7.1.0.tar.gz
 cd VTK-7.1.0 
 mkdir build 
 cd build
 cmake ..
 make 
 sudo make install

Se acorrer o erro *** No rule to make target '/usr/lib/x86_64-linux-gnu/libGL.so', needed by 'lib/libvtkglew-7.1.so.1'. Tente reinstalar a libl1-mesa-glx. 

NOTA: INSTALAR ESSE PACOTE PODE CAUSAR PROBLEMAS COM A INSTALAÇÃO DE CUDA. PROVAVELMENTE VAI SER NECESSÁRIO REINSTALAR O DRIVER DA NVIDIA DEPOIS DE FAZER ISSO.

  sudo apt-get install --reinstall libgl1-mesa-glx

=== Instação da PCL 1.8 (Demora bastante. USAR '-j' PODE TRAVAR A MÁQUINA!)

 wget https://github.com/PointCloudLibrary/pcl/archive/pcl-1.8.0.tar.gz
 tar -xf pcl-1.8.0.tar.gz
 cd pcl-pcl-1.8.0
 mkdir build
 cd build
 cmake ..
 make
 sudo make install

=== Instalações para usar KINECT

 wget http://sourceforge.net/projects/libusb/files/libusb-1.0/libusb-1.0.19/libusb-1.0.19.tar.bz2
 tar -xvf libusb-1.0.19.tar.bz2
 cd libusb-1.0.19
 ./configure
 make
 sudo make install

 git clone git://github.com/OpenKinect/libfreenect.git
 cd libfreenect
 mkdir build
 cd build
 cmake ..
 cp src/libfreenect.pc ../../

 make
 cp ../src/libfreenect.pc.in src/libfreenect.pc 
 cp ../fakenect/fakenect.sh.in fakenect/fakenect.sh
 sudo make install
 sudo ldconfig /usr/local/lib64/
 
Para testar Execute: 

 freenect-glview

=== Instalação da biblioteca G2O:

 wget https://github.com/RainerKuemmerle/g2o/archive/20170730_git.tar.gz -O g2o_20170730.tar.gz
 tar -zxvf g2o_20170730.tar.gz
 cd g2o_20170730
 mkdir build
 cd build
 cmake ..
 make
 sudo make install

=== Faça o link abaixo da boost 
 sudo ln -s /usr/lib/x86_64-linux-gnu/libboost_thread.so /usr/lib/x86_64-linux-gnu/libboost_thread-mt.so

=== Instalação da dlib: 

 git clone https://github.com/davisking/dlib.git
 cd dlib/
 mkdir build
 cd build/
 cmake ..
 make
 sudo make install

=== Instalação da libwnn: 

 git clone http://github.com/filipemtz/libwnn
 cd libwnn
 mkdir build
 cd build
 cmake ..
 make -j 8
 sudo make install
 
=== Instalar a  ZED stereo CÃ¢mera: 2.3.3
a)baixe o arquivo .run do endereco
 https://www.stereolabs.com/developers/release/2.3/
b) Mude o atributo do arquivo para que possa ser executado
  chmod  +x ZED_SDK_Linux_Ubuntu16_v2.3.3.run
c) execute o arquivo e siga a instalação padrão 
 ./ZED_SDK_Linux_Ubuntu16_v2.3.3.run

IMPORTANTE: O SDK da ZED só funciona com CUDA 9.1 e não com CUDA 9.0. Tensorflow só funciona com CUDA 9.0. É possível continuar a instalação da ZED mesmo com a versão incompatível, mas eu imagino que algumas funcionalidades (por exemplo, o estéreo) devem ser prejudicadas, mas fica o aviso.

=== Instalação da GSL 
 wget ftp://ftp.gnu.org/gnu/gsl/gsl-2.4.tar.gz
 tar -zxvf gsl-*.*.tar.gz
 cd gsl-2.4
 ./configure 
 make
 sudo make install

=== Instalação da IMLIB

Vá para a pasta carmen_lcad/ubuntu_packages e execute os comandos abaixo: 

 sudo dpkg -i imlib_1.9.15-20_amd64.deb 
 sudo dpkg -i imlib-devel_1.9.15-20_amd64.deb

TODO: Checar se os passos abaixo são mesmo necessários.

 sudo ln -s /usr/lib64/libgdk_imlib.so.1.9.15 /usr/lib64/libgdk_imlib.a
 sudo ln -s /usr/src/linux-headers-3.8.0-30/ /usr/src/linux

=== Preparação para instalação da MAE e do CARMEN

Edite o .bashrc (gedit ~/.bashrc) e coloque no final

 #CARMEN
 export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig
 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib:/usr/lib/x86_64-linux-gnu:/usr/lib/i386-linux-gnu/:/usr/lib/libkml
 export CARMEN_HOME=~/carmen_lcad

 #OpenJaus
 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$CARMEN_HOME/sharedlib/OpenJAUS/libopenJaus/lib:$CARMEN_HOME/sharedlib/OpenJAUS/libjaus/lib:$CARMEN_HOME/sharedlib/OpenJAUS/ojTorc/lib:$CARMEN_HOME/sharedlib/OpenJAUS/ojIARASim/lib

 #MAE
 export MAEHOME=~/MAE
 export PATH=$PATH:$MAEHOME/bin
 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MAEHOME/lib

 #Darknet
 export DARKNET_HOME=$CARMEN_HOME/sharedlib/darknet
 export LD_LIBRARY_PATH=$DARKNET_HOME/lib:$LD_LIBRARY_PATH

 #CUDA
 export PATH=$PATH:/usr/local/cuda/bin
 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64
 export CUDA_LIBS=$CUDA_LIBS:/usr/local/cuda/lib64/

Atualize as variáveis de ambiente em todos os terminais executando o comando "bash".

=== Se você usa Caffe, siga os passos de instalação listados em https://github.com/LCAD-UFES/carmen_lcad/wiki/Installing-Caffe.

=== Instalação da MAE

Tenha certeza que o bash foi atualizado de forma que as variáveis de ambiente sejam carregadas.

  cd $MAEHOME"
  make

Verifique se a biblioteca da MAE libnet_conn.a foi gerado em MAEHOME/lib e se o compilador da MAE netcomp foi gerado em MAEHOME/bin.

=== Instalação do CARMEN 

IMPORTANTE: Se o seu computador não possui placa de vídeo NVIDIA, adicione o parâmetro "- - nocuda" no configure.

 cd $CARMEN_HOME/src
 ./configure --nojava  --nozlib
 Should the C++ tools be installed for CARMEN: [Y/n] Y
 Should Python Bindings be installed: [y/N] N
 Searching for Python2.4... Should the old laser server be used instead of the new one: [y/N] N
 Install path [/usr/local/]: 
 Robot numbers [*]: 1,2

IMPORTANTE 1: Se der erro na compilação por falta da biblioteca lippivc (modulos Road_finding, moving_objets..) localize a biblioteca libippicv (find /usr/local/ -name "libippicv*" ) e coloque a pasta onde ela está localizada no path, ou simplesmente copie a mesma para a pasta usr/local/lib

IMPORTANTE 2: Em função da ordem de compilação do Carmen, podem aparecer erros do tipo "carmen/web_cam_interface.h: No such file or directory" durante a compilação de alguns módulos. Quando isso acontecer, entre na pasta do modulo (e.g., "web_cam") que apresentou erro, compile o mesmo, e tente novamente. Isso pode acontecer com bibliotecas também durante a fase de linking. Nesse caso, o erro vai ser algo como "cannot find -llane_detector_interface". A solução é a mesma do caso anterior, entre no diretório "lane_detector", compile o módulo, e tente novamente.

=== PASSOS ADICIONAIS PARA INSTALAÇÃO DO COMPUTADOR DA IARA (NÃO TESTADOS!)

a) Para configurar o OpenJAUS siga o tutorial em :
$CARMEN_HOME/sharedlib/OpenJAUS/README_ALBERTO.txt

b) Para que o GPS e o XSENS sejam configurados automaticamente ao serem conectados às portas USB, copie o seguinte arquivo do diretório data do Carmen para sua máquina:
 cd $CARMEN_HOME/data
 sudo cp 99-usb-serial.rules /etc/udev/rules.d/

c) Ajustes na rede para o GPS Trimble
Para conectar o novo GPS Trimble é necessário uma conexão com a Internet dentro da IARA. Optamos por usar um iPhone com conexão 3G.
Para o iPhone funcionar no Ubuntu 12.04 é necessário um tanto de coisas... Perdemos o histórico mas dá para achar na Internet (Google iPhone 4S ubuntu 12.04 mount). Precisa instalar uns pacotes (apt-get install ...). Se você tiver sucesso, vai ser possível usar o iPhone como Personal Hotspot, ou seja, usar a Internet de dentro da IARA.
Feito isso, é necessário criar um Gateway da máquina que tem acesso a Internet (car01) para uma subrede da IARA (192.168.0.0 - a subrede de Carro Network). Para isso (ver página de referência em https://help.ubuntu.com/community/Internet/ConnectionSharing (Gateway set up)), considerando o iPhone em eth2 e a subrede da IARA em eth1:
 sudo iptables -A FORWARD -o eth2 -i eth1 -s 192.168.0.0/24 -m conntrack --ctstate NEW -j ACCEPT
 sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
 sudo iptables -t nat -F POSTROUTING
 sudo iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
 sudo iptables-save | sudo tee /etc/iptables.sav

Os comandos acima criam um NAT do iPhone para a subrede da IARA. Em seguida, é necessário editar o /etc/rc.local e adicionar a linha abaixo antes de "exit 0":
 iptables-restore < /etc/iptables.sav
É necessário ainda:
 sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
Para tornar isso permanente, inclua as linhas abaixo em /etc/sysctl.conf:
 net.ipv4.ip_forward=1
 net.ipv4.conf.default.forwarding=1
 net.ipv4.conf.all.forwarding=1
No Network Manager, tem que setar "Use this connection only for resources on its network" (Network Manager->IPv4 Settings->Routes) em todas as redes cabeadas exceto a do iPhone.
Pronto!
