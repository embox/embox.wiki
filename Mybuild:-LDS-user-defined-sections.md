You can specify to which linker section put .text, .rodata, .data and  .bss sections of your module.

Rename your sections:
```
@LinkerSection(text="qt_text",rodata="qt_rodata",data="qt_data",bss="qt_bss")
static module qt {
...
}
```
Notice that many third_party applications include not only .text but also .text._something, so Embox does a number of sections renamings to put these sections altogether.

In order to put these section in some memory regions, we need to declare them first:

lds.conf:
```
region (SDRAM, 0x60300000, 5M)

section (qt_text, SDRAM, SDRAM)
phdr    (qt_text, PT_LOAD, FLAGS(5))

section (qt_rodata, SDRAM, SDRAM)
phdr    (qt_rodata, PT_LOAD, FLAGS(5))

section (qt_data, SDRAM, SDRAM)
phdr    (qt_data, PT_LOAD, FLAGS(6))

section (qt_bss, SDRAM, SDRAM)
phdr    (qt_bss, PT_LOAD, FLAGS(6))
```

Now after building, Qt text, rodata, data and bss section will be located in SDRAM.