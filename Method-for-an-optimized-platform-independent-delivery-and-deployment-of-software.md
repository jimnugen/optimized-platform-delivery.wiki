Authors:
* Altevogt, Peter
* Kehrer, Gerd
* Nugen, James
* Pasichnyk, Ihor
* Rutz, Olaf

## Technical Field
The presentinvention is related to the field of delivery and deployment of software and more particularly to a platform independent delivery and deployment of software.
## Background
An important issue of delivery and deployment of software is currently, that separate packageshave to be created and supported by ISVs for different platforms respectively architectures, e.g. for Linux on x86,Linux on IBM Poweror Linux on ARMv8. This is mainly due to the different binaries (executables andsharedlibraries) required by the different platforms(in contrast to text or header files encoded in platform independent ASCII format). This results in a significant logistic overheadand delivery of binary code not leveraging the latest features of the platform. Furthermore, all binaries have to be generated and deployed even when only a small subset of them is really used at customer sites. 
One approach to mitigate this issue is to ship just one package containing software in form of a platform independent intermediate code (e.g. Java bytecode, the LLVM Intermediate Representation or LLVM bitcode) and leverage a platform specific interpreter and/or a platform specific just-in-time (JIT) compilerevery time the platform specific binary is required.
We propose a new method to enable the deployment of just one package for several different platformsby generating the platform specific binaries only once at first execution.By using the latest compiler versions here, this would furthermore enable the usage of the latest features of (respectively features unique to) a platform (e.g. new instructions).
## Related Work/Prior Art
In this section we describe various related technologies and point out the differences to our method.
### Fat binaries
A fat binary (or multiarchitecture binary) is a computer executable program which has been expanded (or "fattened") with code native to multiple instruction sets which can consequently be run on multiple processor types. This results in a file larger than a normal one-architecture binary file, thus the name[1]. In contrast to this staticapproach (creating the binaries before delivery and / or execution), in our method the executable has not been statically expanded with code native to multiple instruction sets when creating the software 
package, but instead the native (code) binaries are created dynamically on-demandonly when required for execution.
### Compiling for multiple architectures
This is another method for creating the binaries statically(see the section on fat-binaries above), but placing the object files for each architecture in their own directory instead of one big executable, see [2]or [3].
### IBM Integrated Language Environment (ILE)
In the IBMi Operating System Executables for the ILE Runtime Environment are stored in a format which contains the skeleton and the binary code. The skeleton is an intermediate hardware independent code and the binary code contains the machine specific and executable code. Whenever an ILE Object is started the OS checksthe existence of the binary code (or if it is actual). In case of a missing or outdated binary part the trusted translates creates the binary code from the skeleton and then starts execution. By this method IBMi was able in the past to perform a smooth transition from an IBMi specific processor to POWER.The difference to our solution is, that the objects in the ILE environment contain only one binary format and by that to not implement a multiplatform support. In contrast our solution would allow support of multiple platforms including the ability to add new platforms without changing already delivered content.-
### Virtual Machines: (Java, Groovy, USCD Pascal)
The code is delivered in form of an intermediate language (e.g. Java bytecoderespectively P-code)and requires a virtual machine to be executed on the target platform. Our method does not require this.
### ABAP
The code is delivered in form of ABAP source files and requires an ABAP interpreter on the target platform. Our method does not require this.
### Function multi-versioning in GCC
This is another method for creating the binaries statically, including some code (e.g. for special functions) for various platformsand is therefore quite different from our mentod. See the paragraphs on “Fat binaries” and “Compiling for multiple architectures” above. The binaries detect the special capabilities of a platform during runtime and execute the appropriate code. 
## Summary of the Invention
We propose to generate software packages with:
- the binaries being replaced by platform independent intermediate code(e.g. by aLLVM assembly or LLVM bitcode)
- the platform specific binaries (executables and shared libraries) being represented by empty symbolic links, e.g. using ln-s “” libessl.so
- (backend)compilers for the supported platforms being added to the packages
- a persistent binary-to-platform matrix indicating existence and location of binaries for the supported platforms, see Figure 1.

At the start of the program execution, the loader will(see Figure 2)
- check the type of the current platformusing e.g. lscpuon Linux systems
- check whether there already exists an appropriate binary for the current platform (using the persistent binary-to-platform matrix, see Figure 1)
- if there already exists an appropriate binaryfor the current platform
   - redirect the empty symbolic link to point to that binary (e.g. redirect the empty symbolic link libessl.so to libessl_ppc64.so on an IBM Power system: ln -s libessl.so libessl_ppc64.so)
   - proceed with loading the binary
- if there exists no appropriate binary for the current platform yet
   - create the appropriate binary (e.g. libessl_ppc64.so) using the appropriate (backend)compiler for the current platform(e.g. ppc64)
   - update the binary-to-platform matrixto indicate the existence of the newly created platform specific binary
   - redirect the empty symbolic link to point to that binary(see above)
   - proceed with loading that binary (see above)

It is important to note, that after the first execution of a program on a specific platform, all required binaries will be available and subsequent executions of that program can simply leverage these binaries as if they were provided from the outset.

In another embodiment, a platform specific attribute is added to the binary files located in a file system(e.g. ppc64 to libessl.so), i.e. there might exist several binaries (one for each platform) with identical names in the file system. The loader would then look for the platform specific binary using this new platform specific attribute and then proceed analogous to the link-based embodiment described above. This could be easily implemented leveraging the Alternate Data Streams feature of the Windows NTFS file system, see[3] empty links platform specific binaries x86PPC64ARMv8/usr/ibm/server/usr/ibm/server_x86/usr/ibm/server_ppc64NULL/usr/ibm/libessl.soNULL/usr/ibm/libessl_ppc64.so/usr/ibm/libessl_armv8.soFigure 1: binary-to-platform matrix indicating the existing binaries for each supported platform
Figure 2: flowdiagram of loading a binary (an executable or ashared library)startcheck type of current platform check binary-to-platform matrixto check whetheran appropriate binary for current platform exists?create appropriate binary for current platformupdate binary-to-platform matrixredirect empty symbolic link tothat binaryload the binarystopyesno

References
1.Fat binary.Retrieved September30, 2019, fromhttps://en.wikipedia.org/wiki/Fat_binary#NeXTSTEP_Multi-Architecture_Binaries
2.Compiling for Multiple Architectures: Retrieved September30, 2019, fromhttps://www.gnu.org/software/bash/manual/html_node/Compiling-For-Multiple-Architectures.html
3.Leverage multi-CPU architecture support: Retrieved September30, 2019, fromhttps://docs.docker.com/docker-for-mac/multi-arch/
4.Introduction to Alternate Data Streams. Retrieved September 30, 2019, fromhttps://blog.malwarebytes.com/101/2015/07/introduction-to-alternate-data-streams/





[Altevogt, Peter](https://w3-connections.ibm.com/profiles/html/simpleSearch.do?searchBy=email&lang=en_us&searchFor=peter.altevogt@de.ibm.com)
[Kehrer, Gerd](https://w3-connections.ibm.com/profiles/html/simpleSearch.do?searchBy=email&lang=en_us&searchFor=gerd.kehrer@de.ibm.com)
[Nguyen, Kim](https://w3-connections.ibm.com/profiles/html/simpleSearch.do?searchBy=email&lang=en_us&searchFor=Jim.Nugen@ibm.com)
[Pasichnyk, Ihor](https://w3-connections.ibm.com/profiles/html/simpleSearch.do?searchBy=email&lang=en_us&searchFor=Ihor.Pasichnyk@ibm.com)
[Rutz, Olaf](https://w3-connections.ibm.com/profiles/html/simpleSearch.do?searchBy=email&lang=en_us&searchFor=RUTZ@de.ibm.com)