You can use './scripts/ld_map_info.sh' script for static memory consumption analysis. You can know with it how much memory required for a specific section in an object file. Files are sorted by its section sizes.

For example, to determine how much memory consume each POOL in the system you should use
```
./scripts/ld_map_info.sh build/base/obj/embox-2.o.map "\.bss\.\.reserve\.pool"
```
to determine how much memory require '.text' section for each object file in the system you should use
```
./scripts/ld_map_info.sh build/base/obj/embox-2.o.map "\.text"
```