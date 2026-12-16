# Links to quickly check versions of software

## To follow EasyBuild

-   [FOSS toolchain components by version](https://docs.easybuild.io/common-toolchains/#common_toolchains_overview)

## EasyBuild

| Package | EasyBuild |
|:--------|:----------|
| [EasyBuild](https://pypi.org/project/easybuild/) | [EB Easybuild](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/e/EasyBuild) |
| [gnuconfig](https://github.com/spack/gnuconfig/releases) | / |
| [lzip](https://download.savannah.gnu.org/releases/lzip/) | / | 
| [p7zip](https://github.com/p7zip-project/p7zip/releases) | [EB p7zip](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/p7zip) | 
| [talloc](https://www.samba.org/ftp/talloc/) | / |
| [proot](https://github.com/proot-me/proot/releases)          | / |


## Buildtools package

For buildtools we tend to follow our own approach and not use either CSCS or EasyBuild
for versions.

| Package | EasyBuild | CSCS | Remarks |
|:--------|:----------|:-----|:--------|
| [makeinfo](https://ftp.gnu.org/gnu/texinfo/) (texinfo) | [EB makeinfo](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/makeinfo) |  / |  |
| [Autoconf](https://ftp.gnu.org/gnu/autoconf/) | [EB Autoconf](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/a/Autoconf) | [CSCS Autoconf](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/a/Autoconf) | |
| [Autoconf_archive](https://ftp.gnu.org/gnu/autoconf-archive/) | [EB Autoconf_archive](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/a/Autoconf-archive) | / | |
| [Automake](https://ftp.gnu.org/gnu/automake/) | [EB Automake](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/a/Automake) | [CSCS Automake](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/a/Automake) | |
| [CMake](https://cmake.org/download/) | [EB CMake](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/CMake) | [CSCS CNMake](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/c/CMake) | |
| [Ninja](https://ninja-build.org/) | [EB Ninja](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/n/Ninja) | [CSCS Ninja](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/n/Ninja) | |
| [Doxygen](https://www.doxygen.nl/download.html) | [EB Doxygen](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/d/Doxygen) | [CSCS Doxygen](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/d/Doxygen) | |
| [help2man](https://ftp.gnu.org/gnu/help2man/) | [EB help2man](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/h/help2man) | [CSCS help2man](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/h/help2man) | |
| [libtool](https://ftp.gnu.org/gnu/libtool/) | [EB libtool](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libtool) | [CSCS libtool](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libtool) | |
| [M4](https://ftp.gnu.org/gnu/m4/) | [EB M4](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/M4) | [CSCS M4](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/M4) | |
| [make](https://ftp.gnu.org/gnu/make/) | [EB make](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/make) | [CSCS make](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/make) | |
| [NASM](https://www.nasm.us/) or [NASM GitHub](https://github.com/netwide-assembler/nasm) | [EB NASM](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/n/NASM) | [CSCS NASM](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/n/NASM) | |
| [Yasm](https://github.com/yasm/yasm) | [EB Yasm](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/y/Yasm) | / | |
| [gperf](https://ftp.gnu.org/gnu/gperf/) | [EB gperf](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gperf) | [CSCS gperf](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/gperf) | |
| [sed](https://ftp.gnu.org/gnu/sed/) | / | / | |
| [patchelf](https://github.com/NixOS/patchelf/releases) | [EB patchelf](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/patchelf) | / | Looks like 0.18.0 has trouble with the old SUSE 15 system compiler. |
| [Bison](https://ftp.gnu.org/gnu/bison/) | [EB Bison](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/Bison) | [CSCS Bison](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/b/Bison) | |
| [flex](https://github.com/westes/flex/releases) | [EB flex](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/flex) | [CSCS flex](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/f/flex) | |
| [byacc](https://invisible-mirror.net/archives/byacc/) | [EB byacc](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/byacc) | [CSCS byacc](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/b/byacc) | |
| [re2c](https://github.com/skvadrik/re2c/releases) | [EB re2c](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/r/re2c) | / | Stick to 3.0 on SUSE 15 as newer versions require a newer Python. |
| xxd comes with [vim](https://github.com/vim/vim/tags) | [EB xxd](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/xxd) | / | |

Buildtools-python:

| Package | EasyBuild | CSCS | Remarks |
|:--------|:----------|:-----|:--------|
| [Meson](https://pypi.org/project/meson/#history) | [EB Meson](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/Meson) | [CSCS Meson](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/Meson) | |
| [SCons on GitHub](https://github.com/SCons/scons/releases) or [on download page](https://scons.org/pages/download.html) | [EB SCons](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/SCons) | [CSCS SCons](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/SCons) | |
| [StrEnum](https://pypi.org/project/StrEnum/) | / | / | Needed to install packages on top of cray-python |
| [wheel](https://pypi.org/project/wheel/) | / | / | Needed to install packages on top of cray-python |
| [flit-core](https://pypi.org/project/flit-core/) | / | / | / |


## syslibs library

The original idea was to use the same versions as in SUSE, but as we switched to static linking this
is not really necessary anymore and we can chose to go for the newest versions instead (which may be
better to avoid bugs also).

| Package | SUSE search |
|:--------|:------------|
| [ncurses](https://ftp.gnu.org/pub/gnu/ncurses/) | [SUSE ncurses](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=ncurses) |
| [libreadline](https://ftp.gnu.org/pub/gnu/readline/) | [SUSE libreadline](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=libreadline) |
| [bzip2](https://sourceware.org/git/?p=bzip2.git;a=summary) | [SUSE bzip2](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=bzip2) |
| [zlib](https://zlib.net/) |  ? |
| [lz4](https://github.com/lz4/lz4/releases) | [SUSE lz4](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=lz4) |
| [lzlib](https://download.savannah.gnu.org/releases/lzip/lzlib/) | / |
| [Brotli](https://github.com/google/brotli/releases) | / |
| [cURL](https://curl.se/download/) | / | 
| [expat](https://github.com/libexpat/libexpat/releases) | [SUSE expat](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=expat) |
| [APR](https://apr.apache.org/) | ? |
| [APR-util](https://apr.apache.org/) | ? |
| [file](http://ftp.astron.com/pub/file/) | ? |
| [PCRE2](https://github.com/PhilipHazel/pcre2/releases) | [SUSE pcre2](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=PCRE2) |
| [Serf](https://serf.apache.org/download) | ? |
| [SQLite3](https://www.sqlite.org/) | ? |
| [talloc](https://www.samba.org/ftp/talloc/) | ? |


## systools bundle

| Package | EasyBuild | CSCS |
|:--------|:----------|:-----|
| [GPP](https://github.com/logological/gpp/releases)           | | |
| [htop](https://github.com/htop-dev/htop/releases)            | | |
| [pbzip2](http://compression.great-site.net/pbzip2/)          | [EB PBZIP2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PBZIP2) | \ |
| [libtree](https://github.com/haampie/libtree/releases)       | [EB libtree](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libtree) | [CSCS libtree](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libtree) |
| [tree](https://gitlab.com/OldManProgrammer/unix-tree/-/tags) | | |
| [hwloc for lstopo](https://www.open-mpi.org/projects/hwloc/) | [EB hwloc](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/h/hwloc) |  |
| [proot](https://github.com/proot-me/proot/releases)          | | |


## Lzip-tools bundle

| Package | EasyBuild | 
|:--------|:----------|
| [lzip](https://download.savannah.gnu.org/releases/lzip/) | / |
| [lunzip](https://download.savannah.gnu.org/releases/lzip/lunzip/) | / |
| [plzip](https://download.savannah.gnu.org/releases/lzip/plzip/) | / |
| [lzlib](https://download.savannah.gnu.org/releases/lzip/lzlib/) | / |
| [lziprecover](https://download.savannah.gnu.org/releases/lzip/lziprecover/) | / |
| [tarlz](https://download.savannah.gnu.org/releases/lzip/tarlz/) | / |
| [Zutils](https://download.savannah.gnu.org/releases/zutils/) | / |



## Other packages that we try to build against the SYSTEM toolchain

| Package | EasyBuild | CSCS |
|:--------|:----------|:-----|
| [Go](https://go.dev/dl/) | [EB Go](https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/g/Go/Go-1.17.6.eb) |  / |
| [nano](https://www.nano-editor.org/download.php) | / | [CSCS nano](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/n/nano) |
| [Vim](https://github.com/vim/vim/tags) | [EB Vim](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/v/Vim) | [CSCS Vim](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/v/Vim) |
| [git](https://github.com/git/git/tags) | [EB git](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/git) | [CSCS git](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/git) |
| [Subversion](https://subversion.apache.org/download.cgi) | [EB Subversion](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/Subversion) | [CSCS Subversion](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/Subversion) |
| [Eigen](https://gitlab.com/libeigen/eigen/-/releases) | [EB Eigen](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/e/Eigen) | [CSCS Eigen](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/e/Eigen) |
| [xorg-macros](https://cgit.freedesktop.org/xorg/util/macros) | [EB xorg-macros](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/xorg-macros) | [ CSCS xorg-macros](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/x/xorg-macros) |
| [GNU parallel](https://ftp.gnu.org/gnu/parallel/) | [EB parallel](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/parallel) | [CSCS parallel](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/parallel) |


## Packages specific to the OpenGL bundle

| Package | EasyBuild | CSCS | Downloads |
|:--------|:----------|:-----|:----------|
| [libglvnd](https://github.com/NVIDIA/libglvnd/releases) | [EB libglvnd](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libglvnd) | / |
| [Mesa](https://archive.mesa3d.org/) | [EB Mesa](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/Mesa) | / |
| [libGLU](https://archive.mesa3d.org/glu/) | [EB libGLU](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libGLU) | / |
| [freeglut](https://github.com/freeglut/freeglut/releases) | [EB freeglut](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/freeglut) | / |
| [glew](https://github.com/nigels-com/glew/releases) | [EB glew](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/glew) | / |
| [GLFW](https://github.com/glfw/glfw/releases) | [ EB GLFW](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/GLFW) | / |
| [VirtualGL](https://github.com/VirtualGL/virtualgl/releases) | [EB VirtualGL](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/v/VirtualGL) | / |



## Regular packages in the main stack

| Package | EasyBuild | CSCS | Downloads |
|:--------|:----------|:-----|:----------|
| [blosc](https://github.com/Blosc/c-blosc/releases) | [EB Blosc](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/Blosc) | [CSCS Blosc](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/b/Blosc) |
| [Boost](https://www.boost.org/) | [EB Boost](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/Boost) | / | [Use .tar.bz2](https://boostorg.jfrog.io/artifactory/main/release/) |
| [Brotli](https://github.com/google/brotli/releases) | [EB Brotli](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/Brotli) | / |
| [bzip2](https://sourceware.org/pub/bzip2/) | [EB bzip2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/b/bzip2) | [CSCS bzip2](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/b/bzip2) |
| [cairo](https://www.cairographics.org/) | [EB cairo](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/cairo) | [CSCS cairo](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/c/cairo) |
| [CubeLib](https://www.scalasca.org/scalasca/software/cube-4.x/download.html) | [EB CubeLib](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/CubeLib) | [CSCS CubeLib](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/c/CubeLib) |
| [CubeWriter](https://www.scalasca.org/scalasca/software/cube-4.x/download.html) | [EB CubeWriter](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/CubeWriter) | [CSCS CubeWriter](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/c/CubeWriter) |
| [cURL](https://curl.haxx.se/download/) | [EB cURL](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/cURL) | [CSCS cURL](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/c/cURL) | [Use .tar.xz](https://curl.se/download/) |
| [DB](https://www.oracle.com/database/technologies/related/berkeleydb-downloads.html) | [EB DB](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/d/DB) | / | 
| [DBus](https://dbus.freedesktop.org/releases/dbus/) | [EB DBus](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/d/DBus) | / |
| [double-conversion](https://github.com/google/double-conversion/releases) | [EB d-conv](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/d/double-conversion) | / |
| [ELPA](https://elpa.mpcdf.mpg.de/software/tarball-archive/ELPA_TARBALL_ARCHIVE.html) | [EB ELPA](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/e/ELPA) | [CSCS ELPA](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/e/ELPA) |
| [expat](https://github.com/libexpat/libexpat/releases) | [EB expat](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/e/expat) | [CSCS expat](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/e/expat) |
| [file](https://astron.com/pub/file/) | [EB file](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/file) | / |
| [FFmpeg](https://ffmpeg.org/download.html#releases) | [EB FFmpeg](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/FFmpeg) | [CSCS FFmpeg](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/f/FFmpeg) |
| [FLAC](https://xiph.org/downloads/) or [FLAC on GitHub](https://github.com/xiph/flac/releases) | [EB FLAC](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/FLAC) | / |
| [fontconfig](https://gitlab.freedesktop.org/fontconfig/fontconfig/-/releases) | [EB fontconfig](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/fontconfig) | [CSCS fontconfig](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/f/fontconfig) | [Older versions](https://www.freedesktop.org/software/fontconfig/release/) |
| [freetype](https://download.savannah.gnu.org/releases/freetype/) | [EB freetype](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/freetype) | [CSCS freetype](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/f/freetype) |
| [FriBiDi](https://github.com/fribidi/fribidi/releases) | [EB FriBiDi](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/f/FriBidi) | / |
| [gc](http://hboehm.info/gc/gc_source/) | [EB gc](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gc) | [CSCS gc](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/gc) |
| [gdbm](https://ftp.gnu.org/gnu/gdbm/) | [ EB gdbm](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gdbm) | / |
| [gettext](https://ftp.gnu.org/pub/gnu/gettext/) | [EB gettext](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gettext) | [CSCS gettext](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/gettext) |
| [giflib](https://sourceforge.net/projects/giflib/files/) | [EB giflib](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/giflib) | / |
| [GLib](https://download.gnome.org/sources/glib/) | [EB GLib](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/GLib) | [EB CSCS](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/GLib) |
| [GMP](https://ftp.gnu.org/gnu/gmp/) | [EB GMP](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/GMP) | [CSCS GMP](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/GMP) |
| [gnuplot](http://gnuplot.sourceforge.net/) | [EB gnuplot](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gnuplot) | [CSCS gnuplot](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/gnuplot) |
| [GObject-introspection](https://github.com/GNOME/gobject-introspection/tags) | [EB GObj...](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/GObject-Introspection) | [CSCS GObj...](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/GObject-Introspection) |
| [googletest](https://github.com/google/googletest/releases) | [EB goo...](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/googletest) | [CSCS goo...](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/googletest) | |
| [graphite2](https://github.com/silnrsi/graphite/releases) | [EB graphite2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/graphite2) | / | 
| [GSL](https://ftp.gnu.org/gnu/gsl/) | [EB GSL](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/GSL) | [CSCS GSL](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/g/GSL) |
| [gzip](https://ftp.gnu.org/gnu/gzip/) | [EB gzip](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/g/gzip) | / |
| [HarfBuzz](https://github.com/harfbuzz/harfbuzz/releases) | [EB HarfBuzz](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/h/HarfBuzz) | / |
| [ICU](http://site.icu-project.org/home) | [EB ICU](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/i/ICU) | / |
| [intltool](https://launchpad.net/intltool/+download) | [EB intltool](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/i/intltool) | / |
| [JasPer](https://github.com/jasper-software/jasper/releases) | [ EB JasPer](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/j/JasPer) | [CSCS JasPer](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/j/JasPer) |
| [jbigkit](https://www.cl.cam.ac.uk/~mgk25/jbigkit/download/) | [EB jbigkit](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/j/jbigkit) | / | / |
| [LAME](http://lame.sourceforge.net/) | [EB LAME](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/LAME) | [EB CSCS](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/LAME) |
| [libaec](https://github.com/Deutsches-Klimarechenzentrum/libaec/releases) | [EB libaec](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libaec) | [CSCS libaec](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libaec) |
| [libaom web page](https://aomedia.googlesource.com/aom/) | [EB libaom](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libaom) | / | / |
| [libarchive](https://github.com/libarchive/libarchive/releases) | [EB libarchive](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libarchive) | / |
| [libatomic](https://github.com/ivmai/libatomic_ops/releases) | / | / |
| [libb2](https://github.com/BLAKE2/libb2/releases) | / | / |
| [libcerf](https://jugit.fz-juelich.de/mlz/libcerf/-/releases) | [ EB libcerf](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libcerf) | [CSCS libcerf](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libcerf) |
| [libde265](https://github.com/strukturag/libde265/releases) | [EB libde265](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libde265) | / | / |
| [libdeflate](https://github.com/ebiggers/libdeflate/releases) | [EB libdeflate](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libdeflate) | / |
| [libevent](https://libevent.org/) | [EB libevent](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libevent) | [CSCS libevent](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libevent) |
| [libffi](https://github.com/libffi/libffi/releases) | [EB libffi](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libffi) | [CSCS libffi](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libffi) | [Better use github](https://github.com/libffi/libffi/releases) |
| [libgd](https://github.com/libgd/libgd/releases) | [EB libgd](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libgd) | [CSCS libgd](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libgd) |
| [libgeotiff](https://github.com/OSGeo/libgeotiff) | [EB libgeotiff](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libgeotiff) | / | / |
| [libiconv](https://ftp.gnu.org/pub/gnu/libiconv/) | [EB libiconv](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libiconv) | / |
| [libheif](https://github.com/strukturag/libheif/releases) | [EB libheif](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libheif) | / | / |
| [libidn](https://ftp.gnu.org/gnu/libidn/) | [EB libidn](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libidn) | / |
| [libidn2](https://ftp.gnu.org/gnu/libidn/) | [EB libidn2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libidn2) | / |
| [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/releases) | [EB libjpeg-turbo](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libjpeg-turbo) | [CSCS libjpeg-turbo](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libjpeg-turbo) |
| [libogg](https://www.xiph.org/downloads/) or [GitHub](https://github.com/xiph/ogg/releases) | [EB libogg](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libogg/) | / |
| [libopus](http://opus-codec.org/downloads/) | / | / |
| [libpciaccess](https://cgit.freedesktop.org/xorg/lib/libpciaccess/) | [EB libpciaccess](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libpciaccess) | / |
| [libpng](http://www.libpng.org/pub/png/libpng.html) | [EB libpng](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libpng) | [CSCS libpng](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libpng) |
| [libpsl](https://github.com/rockdaboot/libpsl/releases) | [EB libpsl](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libpsl) | / |
| [libreadline](https://ftp.gnu.org/pub/gnu/readline/) | [EB libreadline](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libreadline) | [CSCS libreadline](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libreadline) |
| [libsndfile](https://github.com/libsndfile/libsndfile/releases) | [EB libsndfile](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libsndfile) | / |
| [libtheora](https://www.theora.org/downloads/) or [GitHub](https://github.com/xiph/theora/tags) | / | / |
| [LibTIFF](https://download.osgeo.org/libtiff/) | [EB LibTIFF](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/LibTIFF) | [CSCS LibTIFF](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/LibTIFF) |
| [libtirpc](https://sourceforge.net/projects/libtirpc/files/libtirpc/) | [EB libtirpc](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libtirpc) | / |
| [libunistring](https://ftp.gnu.org/gnu/libunistring/) | [EB libunistring](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libunistring) | [CSCS libunistring](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libunistring) |
| [libunwind](https://github.com/libunwind/libunwind/releases) | [EB libunwind](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libunwind) | [CSCS libunwind](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libunwind) |
| [libvorbis](https://xiph.org/downloads/) or [GitHub](https://github.com/xiph/vorbis/releases) | [EB libvorbis](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libvorbis) | / |
| [libwebp](https://github.com/webmproject/libwebp/tags) | [EB libwebp](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libwebp) | / |
| [libxml2](https://download.gnome.org/sources/libxml2/) | [EB libxml2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libxml2) | [CSCS libxml2](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libxml2) |
| [libxslt](https://download.gnome.org/sources/libxslt/) | [EB libxslt](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libxslt) | / |
| [libyaml](https://github.com/yaml/libyaml/releases) | [ EB libyaml](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libyaml) |  [CSCS libyaml](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/libyaml) |
| [libzip](https://github.com/nih-at/libzip/releases) | [EB libzip](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/libzip) | / |  |
| [LittleCMS](https://sourceforge.net/projects/lcms/files/lcms/) | [EB LittleCMS](https://github.com/easybuilders/easybuild-easyconfigs/tree/main/easybuild/easyconfigs/l/LittleCMS) | / |   |
| [LLVM](https://github.com/llvm/llvm-project/releases) | [EB LLVM](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/LLVM) | [CSCS LLVM](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/LLVM) |
| [LMDB](https://github.com/LMDB/lmdb/tags) | [EB LMDB](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/LMDB) | [CSCS LMDB](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/LMDB) |
| [lz4](https://github.com/lz4/lz4/releases) | [EB lz4](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/lz4) | [CSCS lz4](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/l/lz4) |
| [lzip](http://download.savannah.gnu.org/releases/lzip/) | / | / |
| [LZO](http://www.oberhumer.com/opensource/lzo/#download) | [EB LZO](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/l/LZO) | / |
| [Mako](https://pypi.org/project/Mako/) | [EB Mako](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/Mako) | [CSCS Mako](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/Mako) |
| [MPC](https://ftp.gnu.org/gnu/mpc/) | [EB MPC](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/MPC) | / |
| [METIS](https://karypis.github.io/glaros/software/metis/overview.html#metis---serial-graph-partitioning-and-fill-reducing-matrix-ordering) | [EB METIS](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/METIS) | [CSCS METIS](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/METIS) |
| [mpdecimal](https://www.bytereef.org/mpdecimal/) | / | / |
| [MPFR](https://ftp.gnu.org/gnu/mpfr/) | [EB MPFR](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/m/MPFR) | [CSCS MPFR](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/m/MPFR) |
| [ncurses](https://ftp.gnu.org/pub/gnu/ncurses/) | [EB ncurses](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/n/ncurses) | [CSCS ncurses](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/n/ncurses) |
| [nlohmann-json](https://github.com/nlohmann/json/releases) | [EB nlo...](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/n/nlohmann_json) | / |  |
| [oneTBB](https://github.com/uxlfoundation/oneTBB/releases) | [EB tbb](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/t/tbb) | / |  |
| [OpenH264](https://github.com/cisco/openh264/releases) | [EB OpenH264](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/o/OpenH264) | / | / |
| [OpenJPEG](https://github.com/uclouvain/openjpeg) | [EB OpenJPEG](https://github.com/easybuilders/easybuild-easyconfigs/tree/main/easybuild/easyconfigs/o/OpenJPEG) | / |   |
| [Pango](https://download.gnome.org/sources/pango/) | [EB Pango](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/Pango) | / |
| [ParMETIS](https://karypis.github.io/glaros/software/metis/overview.html#parmetis---parallel-graph-partitioning-and-fill-reducing-matrix-ordering) | [EB ParMETIS](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/ParMETIS) | [CSCS ParMETIS](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/ParMETIS) |
| [PCRE](https://ftp.pcre.org/pub/pcre/) | [EB PCRE](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PCRE) | [CSCS PCRE](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/PCRE) |
| [PCRE2](https://github.com/PCRE2Project/pcre2/releases) | [EB PCRE2](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PCRE2) | / |
| [Perl](https://www.perl.org/get.html) | [EB Perl](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/Perl) | [CSCS Perl](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/Perl) |
| [PLUMED](https://github.com/plumed/plumed2/releases) | [EB PLUMED](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PLUMED) | [CSCS PLUMED](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/PLUMED) |
| [PROJ](https://proj.org/download.html) | [EB PROJ](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/PROJ) | [CSCS PROJ](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/PROJ) |
| [pixman](https://www.cairographics.org/releases/) | [EB pixman](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/p/pixman) | [CSCS pixman](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/p/pixman) |
| [Qt5](https://download.qt.io/official_releases/qt/) | [EB Qt5](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/q/Qt5) | [CSCS Qt](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/q/Qt) |
| [SCOTCH](https://gitlab.inria.fr/scotch/scotch/-/tags) | [EB SCOTCH](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/SCOTCH) | [CSCS SCOTCH](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/SCOTCH) |
| [snappy](https://github.com/google/snappy/releases) | [EB snappy](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/snappy) | [CSCS snappy](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/snappy) |
| [SQLite](https://www.sqlite.org/) | [ EB SQLite](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/SQLite) | [CSCS SQLite](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/SQLite) |
| [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse/releases) | [EB SuiteSparse](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/SuiteSparse) | / |  |
| [Szip](https://support.hdfgroup.org/ftp/lib-external/szip/) | [EB Szip](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/s/Szip) | [CSCS Szip](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/s/Szip) |
| [Tcl](https://www.tcl-lang.org/) | [ EB Tcl](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/t/Tcl) | [CSCS Tcl](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/t/Tcl) |
| [Tk](https://www.tcl-lang.org//) | [EB Tk](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/t/Tk) | [CSCS Tk](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/t/Tk) |
| [termcap](https://ftp.gnu.org/gnu/termcap/) | / | / |
| [UDUNITS](https://downloads.unidata.ucar.edu/udunits/) | [EB UDNITS](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/u/UDUNITS) | [CSCS UDUNITS](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/u/UDUNITS) |
| [util-linux](https://mirrors.edge.kernel.org/pub/linux/utils/util-linux/) | [EB util-linux](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/u/util-linux) | [CSCS util-linux](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/u/util-linux) |
| [wget](https://ftp.gnu.org/gnu/wget/) | [ EB wget](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/w/wget) | / |
| [x264](http://download.videolan.org/pub/videolan/x264/) | [EB x264](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/x264) | [CSCS x264](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/x/x264) |
| [x265](http://download.videolan.org/pub/videolan/x265/) | [EB x265](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/x265) | [CSCS x265](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/x/x265) |
| [xterm](https://github.com/ThomasDickey/xterm-snapshots/tags) | / | / | [Use tar.gz](https://github.com/ThomasDickey/xterm-snapshots/tags) |
| [XZ](https://tukaani.org/xz/#_stable) | [EB XZ](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/x/XZ) | [CSCS XZ](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/x/XZ) |
| [zlib (classic)](https://zlib.net/) | [EB zlib](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/z/zlib) | [CSCS zlib](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/z/zlib) |
| [zlib-ng](https://github.com/zlib-ng/zlib-ng/releases) | [EB zlib-ng](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/z/zlib-ng)/[EB zlib](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/z/zlib) | / |
| [zstd](https://github.com/facebook/zstd/releases) | [ EB zstd](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/z/zstd) | [CSCS zstd](https://github.com/eth-cscs/production/tree/master/easybuild/easyconfigs/z/zstd) |


