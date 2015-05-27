### Cygwin Windows Port
* Test 2014.6 on Cygwin in Windows 8 64-bits

### Native Windows Port
* Identify required tools:
 * JDK
 * Visual Studio (2015)
 * CCCL
* Build ExtProds: 

| Product   |      Compilation      |  Build Script |
|:----------:|:-------------:|:------:|
| Tcltk            | :white_check_mark: | :red_circle: |
| Java            | :white_check_mark: | :white_check_mark: |
| Tao             | :white_check_mark: | :red_circle: |
| DDS            | :red_circle: | :red_circle: |
| Ant              | :white_check_mark: | :white_check_mark: |
| JacORB       | :white_check_mark: | :white_check_mark: |
| Python         | :white_check_mark: | :white_check_mark: |
| PyModules  | :red_circle: | :red_circle: |
| OmniORB    | :white_check_mark: | :white_check_mark: |
| Mico            | :white_check_mark: | :white_check_mark: |
| Eclipse         | :warning: | :red_circle: |

* Build Tool

| Tool   |      Status      |
|:----------:|:-------------:|
|emacs	|:warning:|
|tat		|:red_circle:|
|expat	|:white_check_mark: |
|loki		|:white_check_mark: |
|extjars	|:warning: |
|antlr	|:white_check_mark:|
|hibernate |:warning:|
|freetype	|:white_check_mark: |
|extpy	|:red_circle:|
|cppunit	|:white_check_mark: |
|getopt	|:warning:|
|FITS	|:white_check_mark: |
|astyle 	|:white_check_mark:|
|swig	|:white_check_mark: |
|xercesc 	|:white_check_mark: |
|xercesj	|:warning:|
|castor	|:warning:|
|gmp	|:white_check_mark:|
|jfree	|:warning:|
|xsddoc	|:warning:|
|extidl	|:red_circle:|
|vtd-xml	|:white_check_mark:|
|oAW	|:warning:|
|shunit2	|:warning: |
|log4cpp	|:white_check_mark:|

* Improve ACS Makefile to use CCCL Wrapper (CL.exe, LIB.exe)
* Build LGPL/CommonSoftware
* Build tests for LGPL/Kit, LGPL/Tools and LGPL/CommonSoftware	
* Pass tests for LGPL/Kit, LGPL/Tools and LGPL/CommonSoftware
* Legend:
 * :white_check_mark: Done 
 * :warning: Skipped 
 * :red_circle: Pending 