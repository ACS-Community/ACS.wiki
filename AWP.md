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
| Tcltk            | <font color="green"> DONE </font> | <font color="red"> PENDING </font> |
| Java            | <font color="green"> DONE </font> | <font color="green"> DONE </font> |
| Tao             | <font color="green"> DONE </font> | <font color="red"> PENDING </font> |
| DDS            | <font color="red"> PENDING </font> | <font color="red"> PENDING </font> |
| Ant              | <font color="green"> DONE </font> | <font color="green"> DONE </font> |
| JacORB       | <font color="green"> DONE </font> | <font color="green"> DONE </font> |
| Python         | <font color="yellow"> DONE </font> | <font color="green"> DONE </font> |
| PyModules  | <font color="red"> PENDING </font> | <font color="red"> PENDING </font> |
| OmniORB    | <font color="green"> DONE </font> | <font color="green"> DONE </font> |
| Mico            | <font color="green"> DONE </font> | <font color="green"> DONE </font> |
| Eclipse         | <font color="yellow"> SKIPPED </font> | <font color="red"> PENDING </font> |

* Build Tool

| Tool   |      Status      |
|:----------:|:-------------:|
|emacs	|<font color="yellow"> SKIPPED </font>|
|tat		|<font color="red"> PENDING </font> (Depends: tcltk IMPORTANT)|
|expat	|<font color="green"> DONE </font> |
|loki		|<font color="green"> DONE </font> |
|extjars	|<font color="yellow"> SKIPPED </font> |
|antlr	|<font color="green"> DONE </font>|
|hibernate |<font color="yellow"> SKIPPED </font>|
|freetype	|<font color="green"> DONE </font> |
|extpy	|<font color="red"> PENDING </font> (Depends: python)|
|cppunit	|<font color="green"> DONE </font> |
|getopt	|<font color="yellow"> SKIPPED </font>|
|FITS	|<font color="green"> DONE </font> |
|astyle 	|<font color="green"> DONE </font>|
|swig	|<font color="green"> DONE </font> |
|xercesc 	|<font color="green"> DONE </font> |
|xercesj	|<font color="yellow"> SKIPPED </font>|
|castor	|<font color="yellow"> SKIPPED </font>|
|gmp	|<font color="green"> DONE </font>|
|jfree	|<font color="yellow"> SKIPPED </font>|
|xsddoc	|<font color="yellow"> SKIPPED </font>|
|extidl	|<font color="red"> PENDING </font> (Depends: TAO)|
|vtd-xml	|<font color="green"> DONE </font>|
|oAW	|<font color="yellow"> SKIPPED </font>|
|shunit2	|<font color="yellow"> SKIPPED </font> |
|log4cpp	|<font color="green"> DONE </font>|

* Improve ACS Makefile to use CCCL Wrapper (CL.exe, LIB.exe)
* Build LGPL/CommonSoftware
* Build tests for LGPL/Kit, LGPL/Tools and LGPL/CommonSoftware	
* Pass tests for LGPL/Kit, LGPL/Tools and LGPL/CommonSoftware	