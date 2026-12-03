# JasPer

-   [JasPer on GitHub](https://github.com/jasper-software/jasper)

    -   [GitHub releases](https://github.com/jasper-software/jasper/releases)

-   [JasPer home page (outdated downloads)](https://www.ece.uvic.ca/~frodo/jasper/)


## General notes

-   Some programs that come with JasPer require GLUT. These are not built.

-   JasPer now also supports HEIC but that support is not included in our builds.


## EasyBuild

-   [JasPer support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/j/JasPer)

-   [JasPer support in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/j/JasPer)


### 2.0.33 from CPE 21.06 on

-   The EasyConfig is derived from the University of Antwerpen one with a version
    bump and change of download location.


### 3.0.4 from CPE 22.06 on

-   Trivial version bump of the EasyConfig

-   Did a check of the tests in the log file and there don't seem to be any new optional
    dependencies.


### Version 4.0.0 from CPE 22.12 on

-   Trivial version bump of the EasyConfig, but we did copy the improved sanity check
    from the EasyBuilders version.

-   For LUMI/23.12, license information was added to the installation and the sanity checks
    were improved.


### Version 4.2.5 from CPE 25.03 on

-   Trivial port of the EasyConfig for 4.0.0 for 24.03/24.11.


### Version 4.2.8 in 25.09

-   Trivial port of the EasyConfig for 4.2.5 in 25.03.

-   Switched to the new EasyConfig parameters.


### Version 4.2.9 from 26.03 on

-   Started as a trivial port of the EasyConfig for 4.2.8 in 25.09.

-   However, we added support for the HEIC image format which pulled in a lot of
    additional dependencies, moving this package to the back of the build chain.

-   Started using `short_description` for better `whatis` information in the module.
