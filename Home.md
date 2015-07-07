Welcome to the wxWidgets-3.0.2-tdm64-gcc-5.1.0-2-compiled-lib wiki!

Here I show how to compile latest wxWidgets library source with latest compiler suite of GCC.
If monolithic build needed then you must specify otherwise builds will be none monolithic by default.

**STEPS TO COMPILE LIBRARIES**

download wxwidgets 3.0.2 source code and extract contents to wxWidgets-3.0.2 folder in C drive
https://www.wxwidgets.org/downloads/

download tdm64-gcc-5.1.0-2
http://tdm-gcc.tdragon.net/download

set environment variable in System options for Path to C:\TDM-GCC-64\bin

run CMD.exe from Windows and type the following:

cd C:\wxWidgets-3.0.2\build\

///Note: -m32 for 32bit build on tdm64 

mingw32-make -f makefile.gcc SHARED=1 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11 -m32"

mingw32-make -f makefile.gcc SHARED=1 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11 -m32"

mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11 -m32"

mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11 -m32"

//Note: Following are for building the 64 bit version

mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=1 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11"

mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=1 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11"

mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=0 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11"

mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=0 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11"

My compiled 8 different libraries output should look like this and can be downloaded from:
my google drive
