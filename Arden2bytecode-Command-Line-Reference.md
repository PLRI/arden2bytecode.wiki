### Name 
arden2bytecode Arden Syntax compiler  
http://github.com/hflicka/arden2bytecode

### Synopsis
`arden2bytecode [OPTIONS] [FILE] [FILE...]`

### Options
* **-h**, **-?**, **--help**  
  Display help to command line options.
* **-c**, **--compile**  
  Compile the input files (must be of .mlm type) and write output of compiler to .class files.
* **-o** FILE, **--output** FILE  
  Output .class file to write compiled MLM to. This is intended to be used in conjunction with **-c**.
* **-r**, **--run**  
  Run the input files directly. The input files must be either .mlm files which will be compiled in-memory or already compiled .class MLMs.
* **-v**, **--verbose**  
  Verbose output mode.  
  For example the input files will be explicitly listed in this mode.
* **-n**, **--nologo**  
  Don't display the header with program name and licensing information.