### Access via command line interface

It's likely that you want to write config with shell commands. This can be done in two ways:
* Recommended way: using `fpga` command like this:
  `fpga load path/to/file`
* Using `dd` command like:
  `dd if=path/to/file of=/dev/fpgaX`

  All the FPGA devices are present in devfs with names fpgaX, where X is FPGA device ID in OS.

### User API 

If you want to write FPGA config from C code, you can use following functions.

File `drivers/fpga/fpga.h`:

* `extern struct fpga *fpga_by_id(size_t id);`

  Obtain `struct fpga *` by its id.
* `extern size_t fpga_max_id(void);`

  Get maximum ID for fpga device, so you can iterate over FPGA devices in `for` loop.

After obtaining `struct fpga *` you may use it's operations to write config to the device.

These 3 functions are expected to be called consequently one by one:

```
struct fpga_ops {
	/* This function should prepare FPGA for data transfer */
	int (*config_init)(struct fpga *fpga);
	/* This function should transfer the config from HPS to FPGA */
	int (*config_write)(struct fpga *fpga, const uint8_t *buf, size_t len);
	/* This function should prepare FPGA for user mode */
	int (*config_complete)(struct fpga *fpga);
};
```
