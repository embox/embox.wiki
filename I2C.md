## User space API
### I2C Read from a device
Use i2c_bus_read() for reading from I2C device. Signature is:
```
extern ssize_t i2c_bus_read(int id, uint16_t addr, uint8_t *ch, size_t sz);
```
, where:
* id - bus number;
* addr - chip address on bus;
* ch - buffer for reading
* sz - buffer size

The function returns number of read bytes in success. Otherwise returns negative value which contains error code of current operation.

### I2C Write to a device
For writing use i2c_bus_write(): Signature is:
```
extern ssize_t i2c_bus_write(int id, uint16_t addr, const uint8_t *ch, size_t sz);
```
, where:
* id - bus number;
* addr - chip address on bus;
* ch - buffer for writing
* sz - buffer size

The function returns number of wrote bytes in success. Otherwise returns negative value which contains error code of current operation.

### I2C Scanning bus
Use  i2c_bus_write() with zero length to know is there device on this address or not.

## I2C adapters
For implementing I2C support you have to design structure `struct i2c_adapter` which must be passed into `i2c_bus_register` as argument. The operations are described in `struct i2c_algorithm` as `i2c_master_xfer` routine. One of arguments is pointer to i2c_msg structure. Direction of operation  (read/write) is coded in `flags` field from i2c_msg. If flag `I2C_M_RD` set than this is read operation otherwise write.

### Supported platform I2C adapters

* STM32Fxx
* i.MX6