# zstd

-   [zstd home page](https://facebook.github.io/zstd)

-   [zstd on GitHub](https://github.com/facebook/zstd)

    -   [GitHub releases](https://github.com/facebook/zstd/releases/)


## EasyBuild

-   [zstd in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/z/zstd)

-   [zstd in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/z/zstd)


### Version 1.5.0 from CPE 21.06 on

-   Our EasyConfig is derived from the EasyBuilders one. We use only EasyBuild-build
    dependencies, the CSCS variant gets gzip and lz4 from the OS.

    We did upgrade to the fresh release 1.5.0.


### Version 1.5.2 for CPE 22.06

-   Trivial port of the EasyConfig


### Version 1.5.5 for CPE 23.09

-   Trivial port of the EasyConfig

-   For LUMI/23.12, license information was added to the installation.


### Version 1.5.7 for CPE 25.03 and later

-   Trivial port of the EasyConfig of 1.5.5 for 24.03 and 24.11.

-   Switched to the new EasyConfig parameters in 25.09.


### Version 1.6.0 for 26.03 and later

-   Trivial port of the EasyConfigs for 1.5.7 in 25.09.

-   Started using `short_description` for better `whatis` information in the module.

