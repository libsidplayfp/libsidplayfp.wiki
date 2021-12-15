# Running the VICE testsuite

Create and enter a fresh directory <_workdir_>.

Clone the projects into the local dir and enter the lib dir:

    git clone https://github.com/libsidplayfp/VICE-testprogs.git

    git clone --recurse-submodules https://github.com/libsidplayfp/libsidplayfp.git

    cd libsidplayfp

Edit the test/test.cpp file and set the ROM paths to point to local copies of the kernal, basic and charset files.

Bootstrap, configure and build the project:

    autoreconf -vfi

    ./configure --enable-testsuite=<workdir>/VICE-testprogs/
    make

*NOTE: Make sure you add the trailing path separator to the testsuite path*

Now run the testsuite:

    test/testsuite.sh

To run a single test use the _test_ program:

    test/test CPU/kdormann/6502_functional_test

The _test_ program supports the following arguments to set the desired chip models:

    --sid <old|new>
    --cia <old|new|4485>
    --vic <pal|ntsc|oldntsc|drean>

*NOTE: when not using the --sid option the emulation is run without any SID chip*