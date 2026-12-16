# libdeflate

-   [libdeflate on GitHub](https://github.com/ebiggers/libdeflate)

    -   [GitHub releases](https://github.com/ebiggers/libdeflate/releases)


## EasyBuild

-   [libdeflate support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libdeflate)

-   No libdeflate support in the CSCS repository


### Version 1.8 from CPE 21.06 on

-   The EasyConfig is derived from the EasyBuilders one with additional documentation
    added.


### Version 1.12 from CPE 22.06 on

-   Trivial version bump of the EasyConfig.


### Version 1.15 from CPE 22.12 on

-   Switched to a CMakeMake build process to align again with the EasyBuilders EasyConfig 
    but otherwise a port of the 1.12 one.
    
-   Did tell CMake to use `lib` instead of `lib64`.


### Version 1.18 from CPE 23.09 on

-   Trivial port of the 1.15 one.
  
-   For LUMI/23.12, license information was added to the installation.

  
### Version 1.19 from LUMI/24.03 on

-   Trivial port of the 1.18 EasyConfig for LUMI/23.12, and version sync with the 
    2023b common toolchain.

    
### Version 1.24 from 25.03 on

-   Trivial port of the 1.19 EasyConfig for 24.03/24.11.


### Version 1.25 from 25.09 on

-   Trivial port of the 1.24 EasyConfig for 25.03.

-   Switched to the new EasyConfig parameters in 25.09.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.


### Version 1.26 from LUMI/26.04 on

-   Mostly a trivial port of the 1.25 EasyConfig for 26.03.
