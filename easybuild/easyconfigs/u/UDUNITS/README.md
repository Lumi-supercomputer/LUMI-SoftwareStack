# UDUNITS

-   [Home page](https://www.unidata.ucar.edu/software/udunits/)

    -   [Download of the last versions in each branch only](https://artifacts.unidata.ucar.edu/service/rest/repository/browse/downloads-udunits/)

-   [EasyBuild download archive for other versions](https://sources.easybuild.io/u/UDUNITS/)

-   [UDUNITS in GitHub](https://github.com/Unidata/UDUNITS-2)


## EasyBuild

-   [UDUNITS in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/u/UDUNITS)

-   [UDUNITS in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/u/UDUNITS)


### 2.2.28 from CPE 21.06 on

-   The EasyConfig is a straightforward adaptation of the EasyBuilders and University
    of Antwerpen ones.

-   Added an additional sanity check from 21.12 on that will likely guarantee that the
    XML data file used by the version 2 libraries can be found.

-   From 23.12 onwards, license information was added to the installation.

-   Switched to the new EasyConfig parameters in 25.09.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.
