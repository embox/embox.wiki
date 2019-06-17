# Running OpenCV on STM32F7Discovery

This section describes some experimental stuff, so there are chances that something doesn't work as expected. Feel free to create new issues, we'll try to figure it out.

OpenCV requires too much read-only memory (it's mostly code), so you have to use QSPI flash to run it.

Brief instruction:

1. Compile this template:
```
 	make confload-platform/opencv/stm32f7discovery
 	make
```
2. Extract readonly sections from ELF
```
	arm-none-eabi-objcopy -O binary build/base/bin/embox tmp.bin \
		--only-section=.text --only-section=.rodata \
		--only-section='.ARM.ex* \
		--only-section=.data
```

3. Now load `tmp.bin` to QSPI memory. Currently there's no easy way to do it with Embox itself, but you can use some third-party scripts etc.

4. Build simple config with `goto` command, write it to regular flash memory

5. Jump to `<start>` symbol of opencv template, this address is stored at the second word of `tmp.bin`
