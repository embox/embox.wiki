[ZX_MINI_PCB_DEBUG_MODULE_CPU_V1](https://gitlab.com/zx-mini/zx-mini-pcb-debug/zx-mini-pcb-debug-module-cpu-v1) is board on [STM32L010K8](https://www.st.com/en/microcontrollers-microprocessors/stm32l010k8.html) chip.

<img src="https://gitlab.com/zx-mini/zx-mini-pcb-debug/zx-mini-pcb-debug-module-cpu-v1/-/raw/master/bom/zx-mini-pcb-debug-module-cpu-v1_3dT.png" align="center">

The board is open-source project. It was been created on KiCad. You can see scheme for it [here](https://gitlab.com/zx-mini/zx-mini-pcb-debug/zx-mini-pcb-debug-module-cpu-v1).

 * Configure and compile with `platform/stm32/l0/zx_mini_pcb_debug_module_cpu_v1` template.

It has: 
1. DIP-switches for connect to MCU:
    1. I2C resistors on SCL, SDA
    1. SPI resistors on NSS and MISO
    1. Demo LED
    1. USART2 to programming connector
    1. BOOT contact
1. LC block for 3 contact ADC
1. HSI for RTC

### POSIX support

As for any other template in Embox, you are able to use POSIX libraries, e.g. pthreads. You can refer to our [Quick Start guide](https://github.com/embox/embox/wiki/Quick-Start) to get started with development under Embox.
