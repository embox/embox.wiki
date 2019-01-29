<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/ea/c4/6d/73/c3/f5/46/e2/stm32f746g-disco/files/stm32f746g-disco.jpg/_jcr_content/translations/en.stm32f746g-disco.jpg" width="320" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after few quite simple steps. Please, read it all before doing anything.
 * Install OpenOCD v0.6.0 or later.
 * Configure and compile with *arm/stm32_f4* template.
 * In command line run
```
    $ sudo openocd -f /usr/share/openocd/scripts/board/stm32f4discovery.cfg
```
 * Load Embox with usual gdb commands
```
    $ gdb build/base/bin/embox
    (gdb) target extended-remote :3333
    (gdb) monitor halt
    (gdb) load
    (gdb) monitor reset
```