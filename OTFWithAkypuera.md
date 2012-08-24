## Configuring Akypuera to compile **otf2paje** (for OTF traces)

__otf2paje__ converts trace files registered in the [Open Trace Format
_1_](http://www.tu-dresden.de/zih/otf/) to the paje's generic file
format. We detail here how to install OTF2 and how to configure
Akypuera to compile __otf2paje__. The `otf2paje` tool is just born,
only states are converted. Contact us if you need more than that (or
implement youself and send us a patch).

### Installing OTF

Download the latest version of OTF from the official repository
and extract it.  As of August 2012, the current version is __1.11.2goldfish__,
so here is the link to download (this may change without notice, so
always check the [official OTF download page for correct download
links](http://www.vi-hps.org/projects/score-p):

        wget http://wwwpub.zih.tu-dresden.de/%7Emlieber/dcount/dcount.php?package=otf&get=OTF-1.11.2goldfish.tar.gz
        tar xfz OTF-1.11.2goldfish.tar.gz
        cd OTF-1.11.2goldfish

__Note:__ We recommend using the version __1.11.2goldfish__ since we
know it works with the current implementation of otf2paje. The reading
library of the OTF file format is continuously evolving, newer
versions might break the compilation of __otf2paje__. If that happens,
let us know (or fix yourself and send us a patch).

Here we are installing OTF in the _/tmp/otf/_ directory (you
can change it to suit your needs). We'll need this to configure
Akypuera in next section. So, as usual, configure, compile and install
Score-P and related utilities:

    ./configure --prefix=/tmp/otf/
    make
    make install

### Compile Akypuera+otf2paje

Here's how to configure, compile and install akypuera with OTF support:

    $ git clone https://github.com/schnorr/akypuera.git
    $ mkdir -p akypuera/build
    $ cd akypuera/build
    $ cmake -DOTF=ON -DOTF_PATH=/tmp/otf/ ..
    $ make
    $ make install

You need to replace */tmp/otf/* by the path where you installed OTF in
your system. Note that the cmake configuration built-in in Akypuera to
find the OTF installation may not work on your system. If that's the
case, you can send us an e-mail showing the directory hierarchy of
your OTF installation. You may fix that by yourself, by tweaking the
**FindOTF.cmake** file in the cmake directory within akypuera.

When you configure akypuera to compile otf2paje, you may want to
specify an installation directory for all the akypuera's binaries. You
do that using cmake, like this (supposing you are inside the build
directory within akypuera's cloned repository and you want to install
everything in */tmp/akypuera/*):

          $ cmake -DOTF=ON -DOTF_PATH=/tmp/scorep/ -DCMAKE_INSTALL_PREFIX=/tmp/akypuera/ ..
          $ make
          $ make install

The contents of /tmp/akypuera when aky is configured with this command are:

    $ find /tmp/akypuera
    /tmp/akypuera/include
    /tmp/akypuera/include/rastro_config.h
    /tmp/akypuera/include/rastro.h
    /tmp/akypuera/bin
    /tmp/akypuera/bin/otf2paje
    /tmp/akypuera/bin/rastro_generate
    /tmp/akypuera/bin/aky_converter
    /tmp/akypuera/bin/rastro_timesync
    /tmp/akypuera/bin/rastro_read
    /tmp/akypuera/lib
    /tmp/akypuera/lib/libaky.so
    /tmp/akypuera/lib/librastro.so

Note the presence of **otf2paje** that was installed.
