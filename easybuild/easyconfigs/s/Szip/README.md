# Szip

Szip is unmaintained software and for almost all uses, libaec is the perfect 
replacement. Szip disappeared from the LUMI software stack in 26.04.

-   [Szip home page](https://support.hdfgroup.org/doc_resource/SZIP/)

    -   [Szip downloads](https://support.hdfgroup.org/ftp/lib-external/szip/)


## EasyBuild

-   [Szip in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/Szip)

-   [Szip in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/Szip)


### Version 2.1.1. from CPE 21.06 on

-   Our EasyConfig is derived from the standard EasyBuilders files.

-   For LUMI/23.12, license information was added to the installation.

-   For the version for LUMI/25.03, we corrected the download URL as that has changed.
    Back-ported to 24.03 and 24.11 to ensure that if these would be reinstalled, the
    sources are still found.

-   Switched to the new EasyConfig parameters in 25.09.

-   Removed in 26.03 as [libaec](../../l/libaec/index.md) proved to be a perfect replacement
    in all use cases we have.
