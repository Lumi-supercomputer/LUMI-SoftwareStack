# LittleCMS technical information

-   [LittleCMS website](https://www.littlecms.com/)
    
-   [LittleCMS on SourceForge](https://sourceforge.net/projects/lcms/)
    
    -   [SourceForge downloads](https://sourceforge.net/projects/lcms/files/lcms/)
    
    
## EasyBuild

-   [LittleCMS support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/main/easybuild/easyconfigs/l/LittleCMS)

-   There is no support for LittleCMS in the CSCS repository

-   [Spack support in the package lcms](https://packages.spack.io/package.html?name=lcms)
    
    
### Version 2.17

-   Started from the EasyBuilders EasyConfig for GCCcore 14.2.0.

-   Noted that two dependencies were missing: zlib and LibTIFF.

-   LUMIfied the EasyConfig.

-   Switched to the new EasyConfig parameters in 25.09.


### Version 2.19.1 from 26.03 on

-   Trivial version bump of the 2.17 EasyConfig for 26.03

-   It turns out that the version is reported as major.minor without patchlevel,
    so the sanity checks needed changes.

-   Started using `short_description` for better `whatis` information in the module.
