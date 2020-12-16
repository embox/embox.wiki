## This topic is described how to port Embox to a new platform based on STM32

There are several STM32 MCU series, among them Embox supports following: F1, F3, F4, F7, L4, H7. Current port of Embox bases on STM32Cube. So you need to add a support STM32Cube for wished serries if you want to add board from do not supported serries. If your series is supported you can selected a closely board, add a "board config" and modify a new template. You also have to start porting with a new BSP module.

The new BSP module also can be copy and modify from the closely board. A new Mybuild file should contains something like following:
```
package platform.stm32.f4.nucleo_f429zi

@BuildArtifactPath(cppflags="-DSTM32F429xx -DUSE_STM32F4XX_NUCLEO_144")
static module nucleo_f429zi_conf extends third_party.bsp.stmf4cube.stm32f4_conf {
	@IncludeExport(path="")
	source "stm32f4xx_hal_conf.h"
}

@BuildDepends(third_party.bsp.stmf4cube.cube)
static module arch extends embox.arch.arch {
	source "arch.c"

	@AddPrefix("^BUILD/extbld/third_party/bsp/stmf4cube/cube")
	source "./STM32CubeF4-1.25.0/Projects/STM32F429ZI-Nucleo/Templates/Src/system_stm32f4xx.c"
}

@Build(stage=1)
@BuildDepends(nucleo_f429zi_conf)
@BuildDepends(third_party.bsp.stmf4cube.cube)
@BuildArtifactPath(cppflags="$(addprefix -I$(EXTERNAL_BUILD_DIR)/third_party/bsp/stmf4cube/cube/STM32CubeF4-1.25.0/, Drivers/BSP/STM32F4xx_Nucleo_144)")
static module bsp extends third_party.bsp.st_bsp_api {
	@AddPrefix("^BUILD/extbld/third_party/bsp/stmf4cube/cube")
	source "./STM32CubeF4-1.25.0/Drivers/BSP/STM32F4xx_Nucleo_144/stm32f4xx_nucleo_144.c"

	@NoRuntime depends third_party.bsp.stmf4cube.cube
	@NoRuntime depends nucleo_f429zi_conf
	@NoRuntime depends arch
}
```

Also the BSP module usualy contains inplamentation of 'embox.arch.arch' interface `static module arch extends embox.arch.arch` in which is placed arch_init() with a system initialization procedure (SystemClock_Config). You can see correct the init procedure in any example for your board in STM32Cube. 'xxx_hal_conf.h' Usually you can copy from another BSP config or see in STM32Cube.


There are some parts in the template you should modify:
 * lds.conf - LDS description. You specify memory regions in it
 * board.config.h - "device tree" for the board. You specify some hardware resources in it
 * mods.conf - a software modules list (system specification). You can be required to specify some options for hardware modules
 * build.conf - compiler options and other artifacts for building. YOu can be requires to modify some CFLAGS for example

The "board config" is a file in 'board_config' folder contains common hardware board resources. For example 'board_config/nucleo_f429zi.conf.h':
```
#include <gen_board_conf.h>
#include <stm32.h>

struct uart_conf uarts[] = {
...
	[3] = {
		.status = ENABLED,
		.name = "USART3",
		.dev = {
			.irqs = {
				VAL("", 39),
			},
			.pins = {
				PIN("TX", PD, PIN_8, AF7),
				PIN("RX", PD, PIN_9, AF7),
			},
			.clocks = {
				VAL("TX",   CLK_GPIOD),
				VAL("RX",   CLK_GPIOD),
				VAL("UART", CLK_USART3),
			}
		},
		.baudrate = 115200,
	},
...
};

EXPORT_CONFIG(UART(uarts))
```
contains descriptions for some available UARTs.

'board_config.h' from template uses the "board config" in following:
```
#include <nucleo_f429zi.conf.h>

CONFIG {
	uarts[2].status = DISABLED;
	uarts[3].status = ENABLED;
	uarts[6].status = ENABLED;
}
```

During porting modifications of 'mods.conf' is usually touching which you want using BSP
```
	include platform.stm32.f4.nucleo_f429zi.bsp
```
and default UART
```
	@Runlevel(1) include embox.driver.serial.stm_usart_f4(baud_rate=115200, usartx=3)
	@Runlevel(1) include embox.driver.diag(impl="embox__driver__serial__stm_usart_f4")
	@Runlevel(1) include embox.driver.serial.stm_ttyS0(baud_rate=115200, usartx=3)
```
uart number 3 and 'embox__driver__serial__stm_usart_f4' module as diag


