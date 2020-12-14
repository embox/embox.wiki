### Description
Time subsytem allows to control time in a system. There are absolute (global) and relative (local) time in the system. Global time presents as world time. Local time shows how much time spend from a system start. Local time can be expressioned through 'jiffies'. It is a base tick counter in a system. You can set up which system jiffies you want with following line in 'mods.conf' `embox.kernel.time.jiffies(cs_name="<clock_sourse_name>")`
For exmample:
```
embox.kernel.time.jiffies(cs_name="cortexm_systick")
```

### Related command line utils
* date
* ticker
* ntpdate

### Drivers API
There are three main object types related to time subsystem: clock source (struct clock_source), event device (struct time_event_device) and counter device (struct time_counter_device). Clock source is a container for other two types. You can declare it with CLOCK_SOURCE_DEF() macro or with clock_source_register() function. You can determine what event and counter devices are used in clock source if yu use CLOCK_SOURCE_DEF() macro. If you use clock_source_register() function you have to determine whole 'struct clock_source'. It is not necessary to set up both event device and counter device. You can set up only event device to enable system jiffies. Or only counter device if you want to use this clock_source as secondary to increase a measuring period precision.

Example:
```
static struct time_event_device cortexm_systick_event = {
	.set_oneshot = cortexm_systick_set_oneshot,
	.set_periodic = cortexm_systick_set_periodic,
	.set_next_event = cortexm_systick_set_next_event,
	.irq_nr = SYSTICK_IRQ,
};

static struct time_counter_device cortexm_systick_counter = {
	.read = cortexm_systick_read,
	.cycle_hz = SYS_CLOCK,
	.mask = SYSTICK_RELOAD_MSK,
};

CLOCK_SOURCE_DEF(cortexm_systick, cortexm_systick_init, NULL,
	&cortexm_systick_event, &cortexm_systick_counter);
```

