# giflib

-   [giflib home page](http://giflib.sourceforge.net/)

-   [giflib on SourceForge](https://sourceforge.net/projects/giflib/)


## EasyBuild

-   [ giflib support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/giflib)

-   There is no support for giflib in the CSCS repository


### Version 5.2.1 from CPE 21.06 on

-   The EasyConfig is derived from the default EasyBuilders EasyConfig file.

-   From LUMI/23.12 on, license info was added to the installation.


### Version 5.2.2 from CPE 25.03 on

-   The EasyConfig is a trivial port of the 24.03/24.11 one.

-   But one change taken from the EasyBuilders version was needed to avoid needing 
    ImageMagick as a build dependency.

-   Switched to the new EasyConfig parameters in 25.09.


### Version 6.1.3 from 26.03 on

-   The EasyConfig is an almost trivial port of the 25.09 one.

-   `gif2rgb` is removed in giflib 6, so the sanity test needed changes.

-   Started using `short_description` for better `whatis` information in the module.
