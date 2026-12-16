# FLAC instructions

-   [FLAC web site](https://xiph.org/flac/)

    -   [Release information](https://ftp.osuosl.org/pub/xiph/releases/flac/)

-   [FLAC on GitHub](https://github.com/xiph/flac)

    -   [Releases](https://github.com/xiph/flac/releases)


## General instructions

-   [Ogg](https://www.xiph.org/ogg/) is an optional but highly recommended dependency.

-   [XMMS](http://www.xmms.org/) is an optional dependency that we did not include
    given that it is of little use on a cluster.

## EasyConfig

-   [FLAC support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/FLAC)

-   There is no support for FLAC in the CSCS repository


### Version 1.3.3 from CPE 21.06 on

-   Our EasyConfig is a combination of the EasyBuilders one and the one used
    at the University of Antwerpen.


### Version 1.3.4 from CPE 22.06 on

-   The EasyConfig is a trivial update of the 1.3.3 one.


### Version 1.4.2 from CPE 22.12 on

-   The EasyConfig is a trivial update of the 1.3.4 one but we copied the improved
    sanity check from the EasyBuilders one.

-   For LUMI/23.12: License information was added to the installation.
  

### Version 1.4.3 from LUMI/24.03 on

-   Trivial port of the EasyConfig for 1.4.2 for LUMI/23.12


### Version 1.5.0 from LUMI 25.03 on

-   Trivial port of the EasyConfig for 1.4.3 for LUMI/24.03

-   Switched to the new EasyConfig parameters in 25.09.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.

