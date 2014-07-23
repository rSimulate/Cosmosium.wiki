[ESA PyKEP Website](http://esa.github.io/pykep/index.html)

# Install Procedure #
1. git clone https://github.com/esa/pykep.git
2. cd pykep/PyKEP
3. if Ubuntu:
  * sudo apt-get install cmake
  * sudo apt-get install libboost-all-dev
  * sudo apt-get install aptitude
4. if Fedora:
  * sudo yum install cmake
  * sudo yum install boost
  * sudo yum install boost-devel
 
5. mkdir build
6. cd build/
7. sudo ccmake ../
8. Press [c] for configure
9. enable BUILD_PYKEP 
  * navigate to it and hit ENTER so it says ON
10. Press [c] again
11. Press [g] to generate a make file

### ensure you are still in the build directory ###
12. sudo make
  * Grab a coffee. This will take a few minutes to compile.
13. sudo make install

### Congratulations! PyKEP is now in your Python site-packages folder, waiting to be used! ###