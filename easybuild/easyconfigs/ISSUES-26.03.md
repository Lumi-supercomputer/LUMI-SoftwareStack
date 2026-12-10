# Known issues in 26.03

-   systools: `lstopo` command may not find a ROCm(tm) library if no ROCm module is loaded.
    We used a workaround in the sanity checks.

    SOLVED: It was only an issue in the containers. In a container without ROCm(tm) installation,
    ROCm(tm) support is not built into `lstopo` and the issue remains hidden. In a container with
    ROCm(tm) support, we needed to add `/opt/rocm-7.2.4/lib` to the search path for the loader via
    a file in `/etc/ld.so.conf.d` and then regenerate the loader cache.

-   Checksum libcerf can have issues so we disabled that one.

-   FFmpeg does not yet compile with cpeAMD in the updated software stack.
