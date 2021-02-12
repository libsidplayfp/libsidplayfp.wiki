# Running the VICE testsuite

Create and enter a fresh directory <_workdir_>.

Clone the projects into the local dir and enter the lib dir:

    git clone https://github.com/libsidplayfp/VICE-testprogs.git

    git clone --recurse-submodules https://github.com/libsidplayfp/libsidplayfp.git

    cd libsidplayfp

Edit the test/test.cpp file and set the ROM paths.

Bootstrap, configure and build the project:

    autoreconf -vfi

    ./configure --enable-testsuite=<_workdir_>/VICE-testprogs/
    make

*NOTE: Make sure you add the trailing path separator to the testsuite path*

Now run the testsuite:

    test/testsuite.sh

To run a single test use the test program:

    test/test CPU/kdormann/6502_functional_test
