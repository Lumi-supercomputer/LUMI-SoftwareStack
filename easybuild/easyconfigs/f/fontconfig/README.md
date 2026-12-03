# fontconfig

-   [fontconfig home page](https://www.freedesktop.org/wiki/Software/fontconfig/)

-   [fontconfig downloads](https://www.freedesktop.org/software/fontconfig/release/)

## EasyBuild

-   [fontconfig in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/fontconfig)

-   [fontconfig in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/f/fontconfig)


### Version 2.13.94 from cpe 21.06 on

-   The EasyConfig is based on the EasyBuilders one with documentation taken from
    the University of Antwerpen one.


### Version 2.14 from CPE 22.06 on

-   Trivial version bump of the EasyConfig of 2.13.94 (which was already kind of a 
    beta version for 2.14)


### Version 2.14.1 from CPE 22.12 on

-   Trivial version bump of the EasyConfig for version 2.14.0.


### Version 2.14.2 from 23.09 on

-   Trivial version bump of the EasyConfig for 2.14.1 to align with 2023a.

-   From LUMI/23.12 on, license information is included in the software installation 
    and both shared and static builds are explicitly enabled.

    
### Version 2.16.2 from 25.03 on

-   Mostly a trivial version bump of the 2.14.2 EasyConfig in 24.03/24.11, but had 
    to change the source URL and the list of files to copy to the licenses subdirectory.


### Version 2.17.0 from 25.09 on

-   Trivial version bump of the 2.16.2 EasyConfig in 25.03.

-   Switched to the new EasyConfig parameters in 25.09.


### Version 2.18.1 from 26.03 on

-   Trivial version bump of the 2.17.0 EasyConfig for 25.09.

-   Started using `short_description` for better `whatis` information in the module.

-   Stuck to 2.18.1 for 26.04 also, as none of the newer 2.18 versions compiled.
    The issue may have been due to the old standard Python version on LUMI as the
    error came from a Python script.
