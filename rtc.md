### Description
RTC (Real-Time Clock) subsystem helps to work with hardware RTC. It is linked with 'time' subsystem through CLOCK_REALTIME or in other words it holds absolute time in the system.

### Related command line utils
You can work with RTC with 'rtc' command. It allows to set/get current time directly to/from RTC chip and check set up an alarm in some period.
It has a simple command-line interface
 * `rtc` - shows current RTC time
 * `rtc -s 2020:11:27:12:10:20` - sets current time to 2020 Nov 27, 12:10:25
 * `rtc -a 2` - set RTC alarm in 2 seconds

### Drivers API
You need to define a 'struct rtc_device' object which contains struct rtc_ops' through RTC_DEVICE_DEF macro
For example
```
static struct rtc_device pl031_rtc_device = {
	.rtc_ops = &pl031_ops
};

RTC_DEVICE_DEF(&pl031_rtc_device);
```

'struct rtc_ops' has the following declaration:
```
struct rtc_ops {
	int (*get_time)(struct rtc_device *, struct tm *);
	int (*set_time)(struct rtc_device *, struct tm *);
	int (*get_alarm)(struct rtc_device *, struct tm *);
	int (*set_alarm)(struct rtc_device *, struct tm *);
	int (*alarm_irq_enable)(struct rtc_device *, int enabled);
};
```
Also it needs to use `void rtc_update_irq(struct rtc_device *rtc, int num, uint32_t events)` in your interrupt handler to notify kernel about an alarm.

### User API
First of all you need to get a RTC device handle. It can be done with `rtc_get_device()`
```
	struct rtc_device *rtc;

	rtc = rtc_get_device(NULL);
```
then you can use follow routines
* `int rtc_get_time(struct rtc_device *rtc, struct tm *tm)` - directly read current time from RTC
* `int rtc_set_time(struct rtc_device *rtc, struct tm *tm)` - directly write current time to RTC
* `int rtc_get_alarm(struct rtc_device *rtc, struct rtc_wkalrm *alarm)` - read alarm time from RTC
* `int rtc_set_alarm(struct rtc_device *rtc, struct rtc_wkalrm *alarm)` - set up alarm time to RTC

where `struct tm` is structure from standard <time.h> header
`struct rtc_wkalrm` declare as
```
struct rtc_wkalrm {
	unsigned char enabled;  /* 0 = alarm disabled, 1 = alarm enabled */
	unsigned char pending;  /* 0 = alarm not pending, 1 = alarm pending */
	struct tm tm;           /* time the alarm is set to */
};
```
Except this you can manage callback handler with the following functions
* `int rtc_irq_register(struct rtc_device *rtc, struct rtc_task *t)`
* `void rtc_irq_unregister(struct rtc_device *rtc, struct rtc_task *t)`
where `struct rtc_task` described as
```
struct rtc_task {
	void (*func)(void *private_data);
	void *private_data;
};
```

