Welcome to the wxWidgets-3.0.2-tdm64-gcc-5.1.0-2-compiled-lib wiki!

Here I show how to compile latest wxWidgets library source with latest compiler suite of GCC.
If monolithic build needed then you must specify otherwise builds will be none monolithic by default.
To compile faster using 4 CPU cores you can add -j4 to compiler option

**STEPS TO COMPILE LIBRARIES**

1. download wxwidgets 3.0.2 source code and extract contents to wxWidgets-3.0.2 folder in C drive
https://www.wxwidgets.org/downloads/

2. download and install tdm64-gcc-5.1.0-2
http://tdm-gcc.tdragon.net/download

3. set environment variable in System options for Path to C:\TDM-GCC-64\bin

4. run CMD.exe from Windows and type the following:

5. cd C:\wxWidgets-3.0.2\build\

Note: -m32 for 32bit build on tdm64 

6. mingw32-make -f makefile.gcc SHARED=1 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11 -m32"

7. mingw32-make -f makefile.gcc SHARED=1 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11 -m32"

8. mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11 -m32"

9. mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11 -m32"

Note: Following are for building the 64 bit version

10. mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=1 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11"

11. mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=1 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11"

12. mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=0 UNICODE=1 BUILD=debug CXXFLAGS="-std=gnu++11"

13. mingw32-make -f makefile.gcc CXXFLAGS="-std=gnu++11" CFG=64 CPP="gcc -E -D_M_AMD64" SHARED=0 UNICODE=1 BUILD=release CXXFLAGS="-std=gnu++11"

My compiled 8 different libraries output should look like this and can be downloaded from:
https://drive.google.com/file/d/0Bz63x1bPD-u4OWx6VHAwQ0pZMHM/view?usp=sharing
You'll still need to get TDM and wxWidgets source code to start making programs.
