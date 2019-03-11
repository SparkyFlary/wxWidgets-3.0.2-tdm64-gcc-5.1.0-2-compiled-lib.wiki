Welcome to the wxWidgets-3.1.2 CodeBlocks compiled library wiki!

Here I show how to compile latest wxWidgets library source with Code Blocks nightly build. I found out that in my experience that wxWidgets tends to only want to compile if using the compiler version that comes with Code Blocks. 
If monolithic build needed then you must specify otherwise builds will be none monolithic by default.
To compile faster using 4 CPU cores you can add -j4 to compiler option

**STEPS TO COMPILE LIBRARIES**

1. download wxwidgets x.x.x source code and extract contents to wxWidgets-x.x.x folder in C drive
https://www.wxwidgets.org/downloads/

2. download and install CodeBlocks
http://www.codeblocks.org/downloads

3. set environment variable in System options for Path to C:\Program Files (x86)\CodeBlocks\MinGW\bin

4. run CMD.exe from Windows and type the following:

5. cd C:\wxWidgets-x.x.x\build\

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
You'll still need need the wxWidgets source code and folder to start making programs.
