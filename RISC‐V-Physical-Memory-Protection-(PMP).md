## Description

The RISC-V PMP driver manages memory protection using the PMP feature of RISC-V processors. It allows for configuring PMP entries to enforce access permissions and protect memory regions, integrating with the system’s memory management.

## Driver API

### Functions

- **`void write_pmpcfg(uint32_t reg, uint32_t value)`**
  - **Description**: Configures access permissions and settings for the PMP entry by writing a `value` to the specified `reg` index of the PMP configuration register.
  - **Parameters:**
    - `reg`: Index of the PMP configuration register.
    - `value`: Value to write to the register.

- **`void write_pmpaddr(uint32_t reg, uint32_t value)`**
  - **Description**: Sets the base address for a memory protection region by writing a `value` to the specified `reg` index of the PMP address register.
  - **Parameters:**
    - `reg`: Index of the PMP address register.
    - `value`: Address value to write to the register.

- **`int pmp_init(void)`**
  - **Description**: Initializes the PMP subsystem by clearing all PMP entries and setting up predefined regions based on configuration options. Prepares the PMP system with default protection regions and settings.
  - **Return Value:** `0` on success.

- **`void set_pmp_entry(unsigned int *index, unsigned int flags, uintptr_t base, size_t size, unsigned long *pmp_addr, unsigned long *pmp_cfg, size_t pmp_count, size_t page_size)`**
  - **Description**: Configures a PMP entry with the specified parameters and updates the `pmp_addr` and `pmp_cfg` arrays. Adjusts the `index` for the next entry. Supports different types of PMP entries:
    - **Top-of-Range (TOR)**: Configures a region where the base address specifies the start of the region, and the size is implied to extend to the end of the addressable memory space.
    - **Naturally Aligned 4-byte (NA4)**: Configures a region aligned to a 4-byte boundary. The base address and size must be aligned to 4 bytes.
    - **Naturally Aligned Power of Two (NAPOT)**: Configures a region where the size is a power of two, and the base address must be aligned to the size of the region.
  - **Parameters:**
    - `index`: Pointer to the current index of the PMP entry to configure.
    - `flags`: Permissions and type of the PMP entry (e.g., read, execute, Top-of-Range).
    - `base`: Base address for the PMP entry.
    - `size`: Size of the memory region to protect.
    - `pmp_addr`: Array of PMP address values to be set.
    - `pmp_cfg`: Array of PMP configuration values to be set.
    - `pmp_count`: Total number of PMP registers available.
    - `page_size`: Size of a memory page, used to determine entry granularity.

## Example Usage

```c
// Initialize variables for configuring PMP entries
unsigned int index = 0; // Start index for PMP entries
unsigned int flags = PMP_R | PMP_X | PMP_TOR; // Configuration flags for read, execute, and top-of-range permissions
uintptr_t base = 0x80000100; // Base address for the memory protection region
size_t size = 0x1000; // Size of the memory region to protect (4 KB)

// Arrays to hold PMP address and configuration values
unsigned long pmp_addr[PMP_NUM_REGISTERS] = {0}; // Array to store PMP address values
unsigned long pmp_cfg[(PMP_NUM_REGISTERS + 3) / 4] = {0}; // Array to store PMP configuration values

size_t pmp_count = PMP_NUM_REGISTERS; // Total number of PMP registers available
size_t page_size = 0x1000; // Size of a memory page (4 KB)

// Configure PMP entries with the specified parameters
set_pmp_entry(&index, flags, base, size, pmp_addr, pmp_cfg, pmp_count, page_size);

```