# TODOs for 26.03

## When going to the container

-   If Cray Python is in there, correct buildtools-python-26.03-cray-python3.12.eb to use the right version of Cray Python.

    It may be worth checking if it works with newer versions of SCons when using Python 3.12.

    PARTLY DONE: Do we still need StrEnum? I've omitted it as I couldn't install it.
    Adapt README.md if needed!

-   Does graphite on LUMI find freetype? It doesn't in the container. And we may want to move it
    to a different position in the build order to use our freetype. FIXED, made it a dependency.

-   Add webp support to LibTIFF?  And jbig support? Jbig support OK, webp not as that creates a 
    circular dependency.

-   syslibs-26.03-static.eb still causes an invalid escape sequence warning.

-   Download issues:
    -   libcerf checksum.
    -   wget download failed

-   What can we do for GSL in cpeCray? And if it works, have a look at SZ3 in contrib and then 
    at ADIOS2 (add SZ3 support to the cpeCray version).

-   ADIOS2 still fails for partition/G with the GNU compilers
    and it is completely unclear why as there should be no
    difference with partition/C. Or does the Trento module do something special? TRY AGAIN ON
    THE TDS AND FINAL SYSTEM.


## Longer-term

-   SOLVED EasyBlocks have been adapted to avoid run_cmd on EB 5 and later, but the rocm one still
    needs work on EasyBlock.post_install_step() that will no longer exist in EB 6.

-   Look what we can do with git and the partial switch to Rust as a programming language.

-   libtirpc seems to have a lot more options than we use. Regular EasyBuild also does not 
    provide them, so they are likely unimportant.

-   SOLVED How can JasPer be extended with the HEIC codec? Very low priority as this is likely not needed
    in HPC applications.

    JasPer has been extended with HEIC support which brings in a lot of new dependencies.

-   gdbm is an optional dependency of Perl but that would probably move it too far down in the build sequence.

-   libsndfile: Likely wrong in the EasyBuilders repository. LAME is not enough to enable MPEG support.

-   SOLVED SCOTCH EasyBlock is not ready for EB 6.

-   Can we find a solution for GLib in cpeAMD? It may be a Meson issue...

-   Boost generates a warning about the EasyConfig parameter "parallel" being deprecated, but it appears it may
    come from our custom EasyBlock.


## Towards the EasyBuild community

-   cURL will pick up zstd from the system if it is there. Make it an explicit dependency?

-   Depending on what is the build order of libraries, one can consider adding LibTIFF and libwebp
    as dependencies for libgd.

-   libheif can work with a lot more packages that are already available as EasyConfigs but are not
    used in the libheif EasyConfig. Or is a potential circular dependency the reason why they are
    not included?


## Checksum issues

libaec download location has changed. Downloading from it seems to be a pain.
For now we download manually. Downloading with wget does not seem to work and EasyBuild also
suffers to download.
On the gitlab: "Project 'k202009/libaec' was moved to 'dkrz-sw/libaec'. Please update any links and bookmarks that may still have the old path."

libcerf-3.3

xkbcommon-1.13.1.tar.gz in X11 bundle
xkeyboard-config-2.47.tar.xz in X11 bundle
