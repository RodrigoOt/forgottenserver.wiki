### 1. Install the required software

The following commands will install Bash, Git, CMake, g++ and the libraries used by The Forgotten Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

	# cd /usr/ports/shells/bash && make install clean BATCH=yes
	# cd /usr/ports/devel/git && make install clean BATCH=yes
	# cd /usr/ports/devel/cmake && make install clean BATCH=yes
	# cd /usr/ports/lang/gcc47 && make install clean BATCH=yes
	# cd /usr/ports/lang/luajit && make install clean BATCH=yes
	# cd /usr/ports/textproc/libxml2 && make install clean BATCH=yes
	# cd /usr/ports/devel/boost-libs && make install clean BATCH=yes
	# cd /usr/ports/math/gmp && make install clean BATCH=yes
	# cd /usr/ports/databases/mysql-connector-c && make install clean BATCH=yes

#### 2. Download the source code

	$ git clone https://github.com/otland/forgottenserver.git

#### 3. Generate the build files

	$ cd forgottenserver
	$ mkdir build && cd build
	$ CXX=g++47 cmake ..

#### 4. Build

	$ make
