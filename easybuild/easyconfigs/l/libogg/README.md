# libogg instructions

-   [libogg web site](https://www.xiph.org/ogg/)

    -   [downloads via the web site](https://www.xiph.org/downloads/)

-   [libogg on GitHub](https://github.com/xiph/ogg)

    -   [libogg releases on GitHub](https://github.com/xiph/ogg/releases)


## General information

-   libogg has a configure - make - make install build process.


## EasyConfig

-   [libogg in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libogg)

-   There is no support for libogg in the CSCS repository


### 1.3.5 from CPE 21.06 on

-   The EasyConfig is a mix of the one from the EasyBuilders repository and the
    one developed before there was official support at the University of Antwerpen.

-   For LUMI/23.12, license information was added to the installation and sanity checks
    were improved.

    
### 1.3.6 from 25.03 on

-   The EasyConfig is a trivial port of the 1.3.5 EasyConfig for 24.03/24.11.

-   Switched to the new EasyConfig parameters in 25.09.
 
-   Started using `short_description` in 26.03 for better `whatis` information in the module.
   