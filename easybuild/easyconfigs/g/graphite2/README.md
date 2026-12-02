# graphite2

-   [Web site](https://graphite.sil.org/)
    
-   [Code on GitHub](https://github.com/silnrsi/graphite/)
    
    -   [GitHub releases](https://github.com/silnrsi/graphite/releases)
    
    
## EasyBuild

-   [graphite2 support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/graphite2)
    
-   There is no support for graphite2 in the CSCS repository.
    
-   [graphite2 in Spack](https://packages.spack.io/package.html?name=graphite2)
    
    
### Version 1.3.14 for cpeGNU 24.03

-   The EasyConfig is developed based on the one in the EasyBuilders repository but
    with the LUST layout and conventions.

-   Needed to add `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` to `configopts` 

-   Switched to the new EasyConfig parameters in 25.09.


### Version 1.3.15 for cpeGNU 26.03

-   Trivial version bump of the EasyConfig for 25.09.

-   Added freetype as an explicit dependency as it was picking this from the system.

-   Started using `short_description` for better `whatis` information in the module.
