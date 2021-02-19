[LVGL](https://lvgl.io/) is a Light and Versatile Graphics Library.

You can easily run LVGL under Embox. First of all, you have to specify the library itself in `conf/mods.conf`:

```
include third_party.lib.lvgl
```

Then, you can add display and input devices porting layer:

```
    include third_party.lib.lvgl_display_port_memcpy
    include third_party.lib.lvgl_input_dev_port
```

Finally, you can include any standard (or your own) LVGL application. For example,

```
include project.lvgl.cmd.lvgl_demo
```

All this is perfectly run on any platform. For example, QEMU/i386 or STM32.

You can try Embox+LVGL with `project/lvgl/templates/`.

For example, to start with LVGL under QEMU follow the next steps:

* `make confload-project/lvgl/x86_qemu`
* `make`
* `./scripts/qemu/auto_qemu`
* LVGL demo starts automatically. You can also edit LVGL library and examples configuration in `conf/lvgl`, then rebuild and run again.