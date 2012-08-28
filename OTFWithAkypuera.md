## Configuring Akypuera to compile **otf2paje** (for OTF traces)

__otf2paje__ converts trace files registered in the [Open Trace Format (OTF)
_1_](http://www.tu-dresden.de/zih/otf/) to the paje's generic file
format. We detail here how to install OTF and how to configure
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

### Tracing a MPI application with VampirTrace

The following paragraph was copied from the [VampirTrace website](http://www.tu-dresden.de/die_tu_dresden/zentrale_einrichtungen/zih/forschung/software_werkzeuge_zur_unterstuetzung_von_programmierung_und_optimierung/vampirtrace).

> The VampirTrace library allows MPI communication events of a
> parallel program to be recorded as a trace file. Additionally,
> certain program-specific events can also be included. To record MPI
> communication events, simply relink the program with the VampirTrace
> library. A new compilation of the program source code is only
> necessary if program-specific events should be added.

Additionally, VampirTrace generates trace files in OTF - Open Trace
Format, just what we need to use __otf2paje__. So let's install
VampirTrace to get some traces of MPI applications. Here are the
instructions for version __5.13.1__, for which we know it works with
the current akypuera's otf2paje. If another version is already present
in the [VampirTrace
website](http://www.tu-dresden.de/die_tu_dresden/zentrale_einrichtungen/zih/forschung/software_werkzeuge_zur_unterstuetzung_von_programmierung_und_optimierung/vampirtrace)
and you found compilation problems, let us know (or fix yourself and
send us a patch).

      http://wwwpub.zih.tu-dresden.de/%7Emlieber/dcount/dcount.php?package=vampirtrace&get=VampirTrace-5.13.1.tar.gz
      tar xfz VampirTrace-5.13.1.tar.gz
      cd VampirTrace-5.13.1
      ./configure --prefix=/tmp/vampirtrace/
      make
      make install

Suppose you have a MPI application in source file ring.c,
compile it this way using the __vtcc__ script from VampirTrace:

        vtcc -vt:cc mpicc ring.c -o ring

You can also [check VampirTrace's User
Manual](http://www.tu-dresden.de/die_tu_dresden/zentrale_einrichtungen/zih/forschung/software_werkzeuge_zur_unterstuetzung_von_programmierung_und_optimierung/vampirtrace/dateien/VT-UserManual-5.13.1.pdf)
for the complete documentation. The run the application to trace it
(remember to correctly configure your LD_LIBRARY_PATH to point to the
directory containing VampirTrace libraries:

          export LD_LIBRARY_PATH=/tmp/vampirtrace/lib
          mpirun -np 5 ./ring

You'll get these files (one trace file per process plus others),
generated by VampirTrace.

       ./ring
       ./ring.0.def.z
       ./ring.1.events.z
       ./ring.2.events.z
       ./ring.3.events.z
       ./ring.4.events.z
       ./ring.5.events.z
       ./ring.otf
       ./ring.thumb


### Converting OTF traces to a Paje trace file

To convert to Paje, run otf2paje like this (the unique argument is the OTF anchor file):

      $ otf2paje ring.otf > otf.trace

The file otf.trace will contain the converted events in the Paje file
format. You can use `pj_dump` or a visualization tool to analyze that
trace, such as Paje.

### Note

__otf2paje__ accepts parameters (that you can check with
__--help__). As of August 2012, here are the options:

             $ ./otf2paje --help
             Usage: otf2paje [OPTION...] ANCHORFILE
             Converts _merged_ OTF trace files to the Paje file format

               -b, --basic                Avoid extended events (impoverished trace file)
               -d, --dummy                Read input traces but won't translate (no output)
               -i, --ignore-errors        Ignore errors
               -l, --no-links             Don't convert links
               -m, --comment=COMMENT      Comment is echoed to output
               -n, --commentfile=FILE     Comments (from file) echoed to output
               -o, --only-mpi             Only convert MPI states
               -s, --no-states            Don't convert states
               -z, --normalize-mpi        Try to normalize MPI state names
               -?, --help                 Give this help list
                   --usage                Give a short usage message
