# PortEnstein
### A portable executable of ECWolf for linux with the power of... zip files?

This project relies on prebuilt libraries where I will provide the sources for here:
* https://maniacsvault.net/ecwolf/download.php
    *  ecwolf-[version] _ [arch].deb -> ecwolf-[version] _ [arch].zip:
        * data.tar.xz:
            * /usr/games/ecwolf -> [ECWolf-Folder]/ecwolf
* https://koji.fedoraproject.org/koji/packageinfo?packageID=667
    * bzip2-libs-[version].fc[version].[arch].rpm -> bzip2-libs-[version].fc[version].[arch].zip:
        * /usr/lib64/libbz2.so.1.0.8 -> [ECWolf-Folder]/libbz2.so.1.0