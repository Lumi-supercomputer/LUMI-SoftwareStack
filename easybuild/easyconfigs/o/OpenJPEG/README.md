# OpenJPEG technical information

-   [OpenJPEG website](https://www.openjpeg.org/)

-   [OpenJPEG on GitHub](https://github.com/uclouvain/openjpeg)
    
    -   [GitHub releases](https://github.com/uclouvain/openjpeg/releases)


## EasyBuild

-   [OpenJPEG in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/main/easybuild/easyconfigs/o/OpenJPEG)

-   There is no support for OpenJPEG in the CSCS repository.

-   [openjpeg in the Spack repository](https://packages.spack.io/package.html?name=openjpeg)


### Version 2.5.3 for 25.03

-   Started from the EasyBuilders EasyConfig for GCCcore 14.2.0

-   Added the missing dependency LittleCMS.

-   LUMIfied the EasyConfig.


### Version 2.5.4 for 25.09

-   Trivial port of the EasyConfig of 2.5.3 for 25.03.

-   Renamed the downloaded sources so that the package could be used in a Bundle.

-   Switched to the new EasyConfig parameters in 25.09.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.
