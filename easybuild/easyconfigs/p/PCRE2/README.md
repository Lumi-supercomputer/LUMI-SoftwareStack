# PCRE2

-   [PCRE/PCRE2 home page](http://www.pcre.org/)

-   [PCRE2 GitHub](https://github.com/PCRE2Project/pcre2)

    -   [PCRE2 releases on GitHub](https://github.com/PCRE2Project/pcre2/releases)


## EasyBuild

-   [PCRE2 in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PCRE2)

-   [PCRE2 in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/PCRE2)


### Version 10.37 from CPE 21.08 on

-   The EasyConfig is derived from the University of Antwerpen one as that one builds
    a more fully featured version of the library.


### Version 10.40 from CPE 22.06 on

-   Trivial port of 10.37, but with a switch to GitHub for sources.


### Version 10.42 from CPE 23.09 on

-   Trivial version bump of the 10.40 one.

-   For LUMI/23.12, license information was added to the installation.

  
### Version 10.45 for LUMI/25.03

-   Trivial version bump of the 10.42 EasyConfig.

-   Files to copy the license information had changed though.


### Version 10.47 for LUMI/25.09 and later

-   Trivial version bump of the 10.45 EasyConfig.

-   Switched to the new EasyConfig parameters in 25.09.


### Version 10.49 for LUMI/26.03 and later

-   The EasyConfig is a trivial version bump of the 10.47 EasyConfig.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.
