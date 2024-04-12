## This topic is described how to port Embox to a new platform based on STM32

For porting Embox on your STM32 board you need following:
* an STM32Cube
* Platform modules
* Device tree
* Demo template

### STM32Cube
Embox uses STM32Cube frameworks to supporting STM32. So first of all you need to make available STM32Cube for your series into Embox if it has not added yet. Today Embox supports following series: F1, F3, F4, F7, L1, L4, H7. You can see a actual list in the folder 'third-party/bsp/'. You can see how to add a new STM32Cube in third-party/bsp/stm32f4cube. Here a version for stm32f4 series is placed.

### Platform modules
It also needs at least 
* hal config
* arch
modules, and STM32Cube bsp module

this 3 modules describes in the new paltform package. Look at platform/stm32/f4/nucleo_f429zi/Mybuild for example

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

#### hal config
'hal config' module contains a header for STM32Cube configuration

```
@BuildArtifactPath(cppflags="-DSTM32F429xx -DUSE_STM32F4XX_NUCLEO_144")
static module nucleo_f429zi_conf extends third_party.bsp.stmf4cube.stm32f4_conf {
	@IncludeExport(path="")
	source "stm32f4xx_hal_conf.h"
}
```
this module is inherited from `third_party.bsp.stmf4cube.stm32f4_conf`
it is an abstract module describe in third-party/bsp/stm32f4cube/Mybuild
```
package third_party.bsp.stmf4cube

abstract module stm32f4_conf {
}
```
It is also declared that during the STM32Cube build macros "STM32F429xx" and "USE_STM32F4XX_NUCLEO_144" will be specified

#### arch
Module 'arch' specifies arch API. arch_init() routine is called on a zero stage of system initialization. So frequencies and other sytem option is a good place to be set up

```
@BuildDepends(third_party.bsp.stmf4cube.cube)
static module arch extends embox.arch.arch {
	source "arch.c"

	@AddPrefix("^BUILD/extbld/third_party/bsp/stmf4cube/cube")
	source "./STM32CubeF4-1.25.0/Projects/STM32F429ZI-Nucleo/Templates/Src/system_stm32f4xx.c"
}
```
Look at 'third-party/bsp/stm32f4cube/arch.c'
```
static void SystemClock_Config(void)
{
  RCC_ClkInitTypeDef RCC_ClkInitStruct;
  RCC_OscInitTypeDef RCC_OscInitStruct;

  /* Enable Power Control clock */
  __HAL_RCC_PWR_CLK_ENABLE();

  /* The voltage scaling allows optimizing the power consumption when the device is
     clocked below the maximum system frequency, to update the voltage scaling value
     regarding system frequency refer to product datasheet.  */
  __HAL_PWR_VOLTAGESCALING_CONFIG(PWR_REGULATOR_VOLTAGE_SCALE1);

  /* Enable HSE Oscillator and activate PLL with HSE as source */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_BYPASS;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLM = 8;
  RCC_OscInitStruct.PLL.PLLN = 360;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
  RCC_OscInitStruct.PLL.PLLQ = 7;
  if(HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    /* Initialization Error */
    //Error_Handler();
  }

  if(HAL_PWREx_EnableOverDrive() != HAL_OK)
  {
    /* Initialization Error */
    //Error_Handler();
  }

  /* Select PLL as system clock source and configure the HCLK, PCLK1 and PCLK2
     clocks dividers */
  RCC_ClkInitStruct.ClockType = (RCC_CLOCKTYPE_SYSCLK | RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2);
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV4;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV2;
  if(HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_5) != HAL_OK)
  {
    /* Initialization Error */
   // Error_Handler();
  }
}

void arch_init(void) {

	SystemInit();
	HAL_Init();

	SystemClock_Config();
}

```

#### STM32Cube bsp module
Some drivers in Embox use BSP part from STM32Cube. You need `STM32Cube bsp module` to use it
```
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

### Device tree
Some drivers for STM32 base on Device-tree subsystem, for example serial driver.
It needs to add 'device tree specification' file and 'devices configuration' file.
'Device tree specification' describes all devices for your board. Look at board_config/nucleo_f429zi.conf.h
```
#include <gen_board_conf.h>
#include <stm32.h>

struct uart_conf uarts[] = {
	[2] = {
		.status = DISABLED,
		.name = "USART2",
		.dev = {
			.irqs = {
				VAL("", 38),
			},
			.pins = {
				PIN("TX", PA, PIN_2, AF7),
				PIN("RX", PA, PIN_3, AF7),
			},
			.clocks = {
				VAL("TX",   CLK_GPIOA),
				VAL("RX",   CLK_GPIOA),
				VAL("UART", CLK_USART2),
			}
		},
		.baudrate = 115200,
	},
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
	[6] = {
		.status = ENABLED,
		.name = "USART6",
		.dev = {
			.irqs = {
				VAL("", 71),
			},
			.pins = {
				PIN("TX", PC, PIN_6, AF8),
				PIN("RX", PC, PIN_7, AF8),
			},
			.clocks = {
				VAL("TX",   CLK_GPIOC),
				VAL("RX",   CLK_GPIOC),
				VAL("UART", CLK_USART6),
			}
		},
		.baudrate = 115200,
	},
};

struct spi_conf spis[] = {
	[1] = {
		.status = DISABLED,
		.name = "SPI1",
		.dev = {
			.pins = {
				PIN("SCK",  PA, PIN_5, AF5),
				PIN("MISO", PA, PIN_6, AF5),
				PIN("MOSI", PB, PIN_5, AF5),
				PIN("CS",   PA, PIN_4, NOAF),
			},
			.clocks = {
				VAL("SCK",  CLK_GPIOA),
				VAL("MISO", CLK_GPIOA),
				VAL("MOSI", CLK_GPIOB),
				VAL("CS",   CLK_GPIOA),
				VAL("SPI",  CLK_SPI1),
			}
		},
	},
	[2] = {
		.status = DISABLED,
		.name = "SPI2",
		.dev = {
			.pins = {
				PIN("SCK",  PB, PIN_13, AF5),
				PIN("MISO", PB, PIN_14, AF5),
				PIN("MOSI", PB, PIN_15, AF5),
				PIN("CS",   PB, PIN_12, NOAF),
			},
			.clocks = {
				VAL("SCK",  CLK_GPIOB),
				VAL("MISO", CLK_GPIOB),
				VAL("MOSI", CLK_GPIOB),
				VAL("CS",   CLK_GPIOB),
				VAL("SPI",  CLK_SPI2),
			}
		},
	},
};

EXPORT_CONFIG(UART(uarts), SPI(spis))
```
UARTs and SPIs described in it

You need board.conf.h file in a template to use device tree. Look at 'platform/stm32/templates/f4/nucleo_f429zi/board.conf.h'

```
#include <nucleo_f429zi.conf.h>

CONFIG {
	/* uarts */
	uarts[2].status = DISABLED;
	uarts[3].status = ENABLED;
	uarts[6].status = ENABLED;

	/* spis */
	spis[1].status  = ENABLED;
	spis[2].status  = DISABLED;
}
```


### Demo template

There are some parts in the template:
 * lds.conf - LDS description. You specify memory regions in it
 * board.config.h - "device tree" for the board. You specify some hardware resources in it
 * mods.conf - a software modules list (system specification). You can be required to specify some options for hardware modules
 * build.conf - compiler options and other artifacts for building. YOu can be requires to modify some CFLAGS for example

'mods.conf' have to use the new BSP module 
```
	include platform.stm32.f4.nucleo_f429zi.bsp
```
You also can set up some options. For example default UART
```
	@Runlevel(1) include embox#.driver.serial.stm_usart_f4(baud_rate=115200, usartx=3)
	@Runlevel(1) include embox.driver.diag(impl="embox__driver__serial__stm_usart_f4")
	@Runlevel(1) include embox.driver.serial.stm_ttyS0(baud_rate=115200, usartx=3)
```
uart number 3 and 'embox__driver__serial__stm_usart_f4' module as diag

Except hardware specification you can set your software modules and system specification through adding and deleting particular lines
