## Using akypuera with Conceptual

The following paragraph was copied from the [Conceptual
website](http://www.ccs3.lanl.gov/~pakin/software/conceptual/).

> [coNCePTuaL](http://www.ccs3.lanl.gov/~pakin/software/conceptual/) is
> a tool designed to facilitate rapidly generating programs that measure
> the performance and/or test the correctness of networks and network
> protocol layers. coNCePTuaL centers around a simple, domain-specific
> programming language; a few lines of coNCePTuaL code can produce
> programs that would take significantly more effort to write in a
> conventional programming language.

So, the tool has a MPI backend meaning that you can easily create a
MPI application implemented in C with a few lines in Conceptual code.

### Configuring conceptual to use akypuera automatically

You can configure conceptual to automatically use akypuera in its tests 
by using the following configuration options (in addition with your
own parameters). 

    $ MPILIBS="-laky -lmpi" \
           MPILDFLAGS="-L/usr/lib/akypuera/lib -L/usr/lib/openmpi/lib" \
           MPICFLAGS=-I/usr/include/mpi/ \
           ./configure --prefix=/tmp/conceptual/

Supposing you have the akypuera library installed at
`/usr/lib/akypuera/lib` and the MPI library at `/usr/lib/openmpi/lib`,
with headers at `/usr/include/mpi`. The prefix parameter tells you
where you are going to install Conceptual.

__Note__: you need to pass `-laky` __before__ `-lmpi` so the akypuera
library can intercept the MPI calls. If you don't do that, you'll
still be able to run the MPI application afterwards, but it will not
be traced. The main symptom of this error is the lack of `rastro-*.rst` 
files in the directory where you launched the program.

Configuring conceptual this way is optional, but if you don't do it, 
you'll have to request conceptual to use akypuera each time you compile 
any scripts. 

### Generating the MPI application by running conceptual

After you configured and installed conceptual as previously described,
you can run the tool with one of the conceptual examples distributed
in the package. Let's take the __hotpotato.cnptl__ example to
illustrate how to use conceptual and run the MPI application.

You'll need to use Conceptual's __c_mpi__ backend to generate MPI
code. If you configured conceptual to automatically use akypuera, 
you can run it like this:

     $ /tmp/conceptual/bin/ncptl --backend=c_mpi --tasks=10 hotpotato.ncptl

If not, you have to specifically request for it now with a shell variable declaration:

     $ MPILDFLAGS="-laky" \
        /tmp/conceptual/bin/ncptl --backend=c_mpi --tasks=10 hotpotato.ncptl

The __ncptl__ program is conceptual's parser and code generator. You
need to specify the number of tasks that will be transformed in the
number of MPI processes. After this command, if everything went
well, you end up with a __hotpotato__ binary. To see if it is properly
linked against akypuera, check if the output of `ldd` contains
`libaky.so`:

    $ ldd hotpotato | grep libaky.so
           libaky.so => /usr/lib/akypuera/libaky.so (0x00007f2bf647e000)

If the output of ldd looks like the one above, you're all set.

### Executing the MPI code to produce the traces

To avoid clock desynchronization issues, you should run `rastro_timesync` right before you start your MPI application. The time reported by each host's clock is saved for later.

   $ rastro_timesync `cat hostfile` > /tmp/rasto-sync

Then, just run the generated MPI application as usual (the number of processes must be equal to the number of tasks
provided as argument to ncptl):

    $ mpirun -machinefile hostfile -np 10 ./hotpotato 

And finally, save again the time reported by each host's clock using rastro_timesync (note the >> instead of >). This enables to detect and compensate any clock drift that could occur during the experiment.

   $ rastro_timesync `cat hostfile` >> /tmp/rasto-sync

When the MPI application is executed, akypuera produces 10 __rastro-*.rst__ 
trace files, one per MPI process.

    $ ls rastro-*.rst
        rastro-0-0.rst  rastro-2-0.rst  rastro-4-0.rst  rastro-6-0.rst  rastro-8-0.rst
        rastro-1-0.rst  rastro-3-0.rst  rastro-5-0.rst  rastro-7-0.rst  rastro-9-0.rst

Convert them as usual using __aky_converter__:

    $ aky_converter --sync=/tmp/rasto-sync rastro-*.rst > paje.trace

Also, it is probably a good idea to include the ntcpl logs into the paje trace for archival purposes as it contains precious informations about the experimental conditions experienced. For these files to be produced, you need your conceptual script to contain a log request, such as `task 0 logs elapsed_usecs as "usecs"`. Then, merge all these files into a single one:

    $ ncptl-logmerge -o hotpotato.conceptual.log hotpotato-*.log

Afterward, you can include it to the trace file by adding `--commentfile=hotpotato.conceptual.log` to the __aky_converter__ command line above.