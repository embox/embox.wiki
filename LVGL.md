[LVGL](https://lvgl.io/) is a Light and Versatile Graphics Library.

You can easily run LVGL under Embox. First of all, you have to specify the library itself in `conf/mods.conf`:

```
include third_party.lib.lvgl(lvgl_version="v8.1.0")
```
Note: You can use diferant versions of LVGL: "v7.10.0", "v7.11.0", "v8.1.0".  "v8.1.0" is used by default.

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
* LVGL demo starts automatically. 

You can also edit LVGL library and examples configuration in `conf/lvgl`, then rebuild and run again. Differant versions use different files for configs. "v7.10.0" and  "v7.11.0" use 'lvgl/lv_conf.h' and 'lvgl/lv_ex_conf.h' just as "v8.1.0" uses 'lvgl/lv_demo_conf.h'
