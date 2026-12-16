# x264

The distribution of this code is a mess with a GitLab repository without tags and unclear
versions on the home page so we simply follow the state in EasyBuild.

-   [x264 home page](https://www.videolan.org/developers/x264.html)

-   [x264 GitLab](https://code.videolan.org/videolan/x264)


## EasyBuild

-   [x264 support in the EasyBuilders repository](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/x264)

-   [x264 support in the CSCS repository](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/x/x264)


### Version 20210414 for CPE 21.06

-   The EasyConfig is derived from the EasyBuilders one with some elements taken
    from the University of Antwerpen one.


### Version 20230226 from CPE 22.12 on
    
-   Trivial port of the EasyConfig for 20210414, but with a change to the location
    where we copy the licensing information.


### Version 20250619 from CPE 25.03 on
    
-   Trivial port of the EasyConfig for 20231019 for 24.03/24.11.


### Version 20250831 from CPE 25.09 on

-   Trivial port of the EasyConfig for 20250619 for 25.03.

-   Switched to the new EasyConfig parameters in 25.09.

-   Started using `short_description` in 26.03 for better `whatis` information in the module.
