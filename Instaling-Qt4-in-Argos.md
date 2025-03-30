### Install Qt4 in Argos:

 cd ~/packages_carmen
 wget wget https://www.openssl.org/source/old/1.0.2/openssl-1.0.2u.tar.gz
 tar -xvzf openssl-1.0.2u.tar.gz
 cd openssl-1.0.2u
 ./Configure linux-aarch64 -fPIC shared
 make
 sudo make install
 sudo ldconfig
 sudo updatedb
 cd ../..
 
# wget https://download.qt.io/archive/qt/4.8/4.8.7/qt-everywhere-opensource-src-4.8.7.tar.gz
# tar -xvzf qt-everywhere-opensource-src-4.8.7.tar.gz
# cd qt-everywhere-opensource-src-4.8.7
 git clone https://github.com/wkhtmltopdf/qt.git
 cd qt
 CXXFLAGS="-fpermissive -Wno-deprecated-copy -Wno-class-memaccess -Wno-parentheses -Wno-implicit-fallthrough= -Wno-deprecated-declarations -Wno-unused-function -Wno-misleading-indentation -Wno-cast-function-type -Wno-terminate -Wno-placement-new=" ./configure -prefix /usr/local/qt4.8.7 -opensource -confirm-license -release -shared -no-phonon -no-phonon-backend -no-webkit -openssl -I /usr/local/ssl/include -L /usr/local/ssl/lib

Edit the file src/corelib/global/qglobal.h and, in line 2500, replace the break by a continue.


