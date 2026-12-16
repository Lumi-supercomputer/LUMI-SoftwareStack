# libiconv

-   [libiconv home page](https://www.gnu.org/software/libiconv/)

-   [Download libiconv from the GNU repository](https://ftp.gnu.org/pub/gnu/libiconv/)


## EasyBuild

-   [libiconv support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libiconv)


### 1.16 from 21.06 on

-   We started from an EasyConfig file obtained from the University of Antwerpen
    which already employs gettext (which is in fact the first source of a circular
    dependency as gettext can also benefit from libiconv).


### 1.17 from 22.06 on

-   Trivial port of the 1.16 EasyConfig.

-   For LUMI/23.12, license information was added to the installation.


### 1.18 from 25.03 on

-   Trivial port of the 1.17 EasyConfig from 24.03/24.11.

-   Switched to the new EasyConfig parameters in 25.09.


### 1.19 from 26.03 on

-   Trivial port of the EasyConfig for 1.18 in 25.09.

-   Started using `short_description` for better `whatis` information in the module.
