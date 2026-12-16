# Brotlli

-   [Brotli on GitHub](https://github.com/google/brotli)

    -   [ GitHub releases of Brotli](https://github.com/google/brotli/releases)


## EasyBuild

-   [Brotli in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/Brotli)

-   There is no support for Brotli in the CSCS repository


### Version 1.0.9 from CPE 21.06 on

-   The EasyConfig file is based on one from the University of Antwerpen which itself
    is based on a standard EasyBuilders recipe.

-   From CPE 23.12 on, license information was added and the sanity checks were improved.
    The libraries were also moved from lib64 to lib.


### Version 1.1.0 from CPE 24.03 on

-   Library names have changed for the static version so needed a revision of the build
    process.
 

### Version 1.2.0 from CPE 25.09 on

-   Trivial version change from the 1.1.0 EasyConfig for 25.03.

-   Switched to the new EasyConfig parameters in 25.09.

### Version 1.2.1 from CPE 26.03 on

-   Contains an important security fix! But we did not update old toolchains, but as 26.03
    was still in experimental status, it got adapted.

-   Trivial version change of the 1.2.0 EasyConfig for 25.09.

-   Started using `short_description` for better `whatis` information in the module.
