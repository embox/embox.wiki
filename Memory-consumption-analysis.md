You can use './scripts/ld_map_info.sh' script for static memory consumption analysis. You can know with it how much memory required for a specific section in an object file. Files are sorted by its section sizes.

Use 
```
make -j(nproc) GEN_LINKER_MAP=y
```
to generate map
then

For example, to determine how much memory consume each POOL in the system you should use
```
./scripts/ld_map_info.sh build/base/bin/embox.map "\.bss\.\.reserve\.pool"
```
to determine how much memory require '.text' section for each object file in the system you should use
```
./scripts/ld_map_info.sh build/base/bin/embox.map "\.text"
```