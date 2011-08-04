## Getting the source
To use [arden2bytecode](https://github.com/hflicka/arden2bytecode), first download or clone the source.

You can use `git clone` as follows:  
`git clone git://github.com/hflicka/arden2bytecode.git`

Alternatively, you can download a zipball or tarball from the following URLs:  
Zipball: [https://github.com/hflicka/arden2bytecode/zipball/master](https://github.com/hflicka/arden2bytecode/zipball/master)  
Tarball: [https://github.com/hflicka/arden2bytecode/tarball/master](https://github.com/hflicka/arden2bytecode/tarball/master)

Clone or extract the files to a directory of your choice.

## Building the source
Now that you got the source, you can build it. There are 2 different ways to build it:

1. **Using [Eclipse](http://www.eclipse.org/)**  
   If you want to use Eclipse, import the Eclipse project coming with the source code.  
   1. Choose File -> Import..  
   1. In the import dialog choose "Existing Projects into Workspace" and click "Next"
   1. As root directory, choose the directory where you put the source tree and click "Finish"
1. **Using [Apache Ant](http://ant.apache.org/)**
   1. Using a shell (command line interpreter), switch to the directory containing the source code (build.xml should be located in that directory).
   1. Type `ant compile`

## Launching arden2bytecode
Having built the source, you can now launch the arden2bytecode compiler.
