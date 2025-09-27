This page describes how to use and extend Device Tree (DT) support in Embox. The implementation follows the Linux Kernel style, based on **libfdt**, and enables hardware configuration through a `.dts`/`.dtb` instead of hardcoding parameters in drivers.  

---

## Overview  

- **Device Tree Source (DTS):** Human-readable description of hardware (`.dts`).  
- **Device Tree Blob (DTB):** Compiled binary form of DTS (`.dtb`) that Embox parses at runtime.  
- **libfdt:** Library used by Embox to parse DTBs.  
- **Driver Matching:** Drivers are initialized via their `compatible` strings in the DT.  

With DT support, users can describe peripherals (UART, SPI, GPIO, etc.) for a platform in a `.dts` file and keep board-specific logic out of the kernel.  

---

## Directory Structure  

- `src/init/devicetree_init.c` → initializes DT parsing at boot.  
- `src/lib/libfdt/` → third-party **libfdt** sources.  
- `platform/<vendor>/<board>/dts/` → board-specific DTS files.  
- `build.conf` → enables DT support for the build.  

---

## Building with Device Tree  
 
### 1. Provide a Device Tree Source (DTS)
Example: stm32f429-discovery.dts
```
/dts-v1/;

/ {
    compatible = "st,stm32f429-discovery";

    chosen {
        stdout-path = &usart6;
    };

    soc {
        usart6: serial@40011400 {
            compatible = "st,stm32-usart";
            reg = <0x40011400 0x400>;
            status = "okay";
        };

        adc1: adc@40012000 {
            compatible = "st,stm32-adc";
            reg = <0x40012000 0x400>;
            status = "okay";
        };
    };
};
```

### 3. Compile DTS to DTB

```
dtc -I dts -O dtb -o stm32f429-discovery.dtb stm32f429-discovery.dts
```

### 4. Place the DTB in the build
Copy the .dtb to conf/board.dtb or reference it in your board template.

#### Runtime Initialization
At boot, Embox prints:
```
DT: Running early init...

DT: parsed /soc/usart6
```
This confirms DT is parsed and devices are matched by compatible.

### Testing on STM32F429-Discovery
Connect via ST-LINK and flash Embox.

Use USART6 for console:

**PC6 → FTDI RX**

**PC7 → FTDI TX**

**GND → GND**

Open serial terminal:
```
sudo minicom -b 115200 -D /dev/ttyUSB0
```
You should see Embox boot logs and DT messages.

### Developer Guide: Adding DT Support to a Driver
To make a driver Device Tree–aware:

1. Add a compatible entry
Each driver should declare the list of supported compatibles, e.g.:
```
static const char *dt_compat[] = {
    "st,stm32-usart",
    NULL
};
```

2. Register with DT framework
Use the helper API (from devicetree_init) to search for a node by compatible:
```
void stm32_usart_init_from_dt(void) {
    const void *fdt = devicetree_get_blob();
    int offset = fdt_node_offset_by_compatible(fdt, -1, "st,stm32-usart");

    if (offset >= 0) {
        const uint32_t *reg = fdt_getprop(fdt, offset, "reg", NULL);
        if (reg) {
            uintptr_t base = fdt32_to_cpu(reg[0]);
            stm32_usart_init(base);
        }
    }
}
```


3. Bind driver init to runlevel
In Mybuild:
```
module stm32_usart {
    @Runlevel(2)
    source "stm32_usart.c"
}
```

4. Extend DTS for your peripheral
Add a node with the driver’s compatible string, base address, and status.

5. Test on hardware
Rebuild Embox with your updated DTS and verify the driver is probed.

### Next Steps
- Add helper APIs for parsing interrupts, clocks, and GPIOs.
- Expand DTS coverage for STM32 boards.
- Enable auto-probing of multiple instances (e.g., USART1/2/3).

### References
- [libfdt upstream](https://git.kernel.org/pub/scm/utils/dtc/dtc.git/)
- [Linux Device Tree documentation](https://www.kernel.org/doc/Documentation/devicetree/usage-model.txt)