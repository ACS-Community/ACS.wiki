This page lists project ideas for potential developments and collaborations within the ACS Community. Anyone is free to add ideas and/or pick up ideas for development. Please use the project template provided below.

The ACS Community Board is responsible for evaluating project ideas, assigning a relative priority (within the overall [Community roadmap](https://github.com/ACS-Community/documents/blob/master/roadmap.pdf)), seeking support for development and keeping this page organized.

Note that this is an intermediate staging area to pitch ideas and seek initial interest. Any projects that have been reviewed by the ACB and/or are already being developed should be consolidated in an associated [issue ticket](https://github.com/ACS-Community/ACS/issues). Depending on the complexity and scope, one project proposal could eventually be consolidated into more than one individual task.

### Template Project Title
* **Description:** _What is this project about and what are its goals?_
* **Motivation:** _Why is this project relevant?_
* **Sponsor:** _Who is proposing/supporting/sponsoring this project?_
* **Priority:** _When would we like to see this implemented? (Short-term/Mid-term/Long-term/Nice-to-have, assigned by ACB)_
* **Issue Id:** _Where is this project being developed? ([Link to issue tracker](https://github.com/ACS-Community/ACS/issues/X))_

***

### Reorganize ACS distribution
* **Description:** Improve the way ACS is distributed by avoiding duplicate shipping OS-provided packages, dividing the traditional tarball into modular packages and adjusting the build system accordingly.
* **Motivation:** A large repository makes checking out a full copy impractical, in addition to size restrictions in github. Duplication of third-party binaries is unnecessary if available online. A user could be interested in only certain parts of ACS, or a deployment with limited storage capacity could require deploying only a subset of the distribution (e.g. isolated services; C++ container-only embedded environment).
* **Sponsor:** _TBD_
* **Priority:** _TBD_
* **Issue Id:** [#1](https://github.com/ACS-Community/ACS/issues/1); [#16](https://github.com/ACS-Community/ACS/issues/16); [#17](https://github.com/ACS-Community/ACS/issues/17)

### Port ACS to RHEL/CentOS 7
* **Description:** Port ACS to RHEL 7 (equivalent to CentOS 7 and SL 7) and gcc 4.8.2.
* **Motivation:** Keeping up to date with the latest officially supported Linux OS distribution.
* **Sponsor:** _TBD_
* **Priority:** _TBD_
* **Issue Id:** [#5](https://github.com/ACS-Community/ACS/issues/5)


***

_Preliminary summary of topics._
* Reorganize ACS distribution [#1](https://github.com/ACS-Community/ACS/issues/1)
 * Use Python from Linux distribution [#16](https://github.com/ACS-Community/ACS/issues/16)
 * ACE+TAO RPM [#17](https://github.com/ACS-Community/ACS/issues/17)
 * Repackage ACS into modular pieces
 * Provide a new building system to enable automatic dependency resolution
* Port ACS to RHEL/CentOS 7 [#5](https://github.com/ACS-Community/ACS/issues/5)
* Port ACS to other platforms
 * Port to Ubuntu [#10](https://github.com/ACS-Community/ACS/issues/10)
 * Port to OSX [#23](https://github.com/ACS-Community/ACS/issues/23)
 * Port to Fedora [fork](https://github.com/tstaig/ACS/tree/FedoraPort)
 * Port to Ubuntu [fork](https://github.com/javarias/ACS/tree/ubuntu-port)
 * Port to Debian [fork](https://github.com/labarbas/ACS/tree/debian-port)
 * ACS native Windows porting [#22](https://github.com/ACS-Community/ACS/issues/22)
* Port ACS to embedded platforms
 * Compile ACS for ARM platforms [#3](https://github.com/ACS-Community/ACS/issues/3)
 * Profile ACS container and clients to minimize memory/processor footprint
 * Provide support for RTLinux microkernel as an alternative for the (proprietary) RTAI support.
 * Provide DevIO (hardware driver) community-supported code base (some contributions already exist)
* Profile/audit ACS services and explore alternatives
 * CORBA NC alternatives [#6](https://github.com/ACS-Community/ACS/issues/6)
 * Define metrics to measure services reliability
 * Define monitoring tools for services
 * Explore alternatives for each service (if necessary)
* Development tools
 * Eclipse plugin for ACS Java development [plugin](https://github.com/javarias/acsJava-EclipsePlugin)
 * Integrate ACS development to one or more suitable IDEs
 * Automated ACS testing environment (explore suitable TAT-replacement)
 * Support easy GUI development platform(s) (e.g. IDE plugins)
* Complete BACI implementation for Java and Python [#24](https://github.com/ACS-Community/ACS/issues/24)
* Add generic TMCDB support and tools (e.g. tmcdb-explorer)
* Provide ACS component code generation for all supported languages
 * Code generation based on UML class model
 * Code generation based on state machine models
 * Code generation based on XML spreadsheets for characteristic components
