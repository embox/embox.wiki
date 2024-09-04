# Multiprocessors

this page is mainly about the difference between embox which supports SMP and embox which not. Some parts of current implementation seems not perfert which need to be improved later.

There are main differences for current version, which are divided into following parts:

1. The SMP module and boot APs to work.

2. Independent interrupt for each CPU

3. The scheduling timer stategy

## Boot APs

As usual, the multi-processor booting strategy is normal as most of OS: The BSP starts when it is powered on and begins to perform some initialization operations. The application processor(AP) remains in an uninitialized state until the master processor executes the code of the smp module code.

It's a little different between every architecture cpus to boot. But `smp module` and the `ap_trampoline` code are very critical for each APs to execute normal C code, which all set the environment in every architectures for APs run normally as BSP. (Stack memory, status regster for example) We should take more care of memory allocation of this place.

Embox do above stuffs by creating a shared memory space for communicating important data between BSP and AP, which improves convenience for writing programs and starting multiple CPUs. In other words, the BSP puts the data needed by CPU1 to the memory place belongs to CPU1 in C code, and CPU1 gets the data from the same place and do other thing, just like that. This is pretty straightforward, but it need APs know what exactly cpuid of itself so that can fetch datas from correct place, which maybe need extra work in some architecture as RISCV etc.

## Interrupts for APs

If booting was fine, APs will do very similar initialization stuffs just like what BSP did and jump into an `idle_thread`. The important things to do is enable the ablity of recive interrupt signal for each AP independently, which includes interrupt from clock, interrupt from other CPU, interrupt from IO device. 

### Clock interrupt

Depends on different architectures and different strategies.clock interrupt may come from outside of CPU or inside of CPU. But we should make sure that each AP can accecpt clock interrupt independently.

At the point, clock interrupt happens in at least two ways:  first is that all CPU accept clock interrupt from **one** clock resouce independently, clock interrupt signal forwards to multiple CPUs and only one CPU can aquire it. For this process, it is unknown and random which CPU can aquire this interrupt. Second ways is that each CPU has a completely independent clock resource and aquire clock interrupt signal from its own clock. You may easily tell the biggest difference is the times of interrupt happens. The number of the second case is several times the number of the first case if we do nothing about it.

### IO and IPI interrupt

Well, that quite depends on specific implementation though. In order to do them, we need to read some interrupt controllor specifiations. Not much to say.

## Scheduling timer

This is very important and tricky part of implementation multiprocessor. But first we need to know how `sched_tick_timer` works in uniprocessor system in embox.

Since embox is a Real Time Operating System(RTOS), which has strong requirements for real-time performance. In most of cases, we want the thread which has higher priority runs early. And we assume that the thread with the only highest priority among all threads can be executed quickly without taking up a lot of CPU time, otherwise if user creates one thread which has higher priority than anyone else, but that thread is blocking or looping endlessly. Well, unfortunately there's nothing embox can do for this situation. **Users should be careful not to do this**. Remind again embox would let the only thread which has higher priority than anyone else to execute any cputime it wants. If you not sure whether the thread can complete in given time, just don't set it priority so high and so unique. 

So the `sched_tick_timer` plays a supervisor role of this job in any other case than the silly one. In normal cases, higher priority threads get to run earlier. But when there many threads which have same priority and each one might block, how to make sure the real-time performance? The `sched_tick_timer` does this job for us. **Clock-induced thread switching only occurs when there are multiple threads of the same priority. In other cases it will be determined by the priority of the thread**

We used a variable called `jiffies` ticker to record how much time has passed. This is one of the issues to solve. Remember we got two types of clock interrupts, in second case, kernel will receive several times of interrupt signal than first one. We need a strategy to handle this. Because `jiffies` ticker increasing and launching threads are together, so it's not working thati we just use BSP's clock for `jiffies` ticker, which will lead the APs nearly cannot launch thread through clock interrupt. The [current](https://github.com/embox/embox/pull/3416) strategy is simple and straightforward but it may not good enough.

Another issue is each CPU should have a logic `sched_tick_timer` as a supervisor to ask thread switching. But due to some reasons like compatibility and portability, multiple independent `sched_tick_timer` variables are not implemented in the current version. Instead, a strategy called `timer_sharing` was introduced, which allows a timer to point to multiple double linked `sys_timers_list`. Only when all CPUs delete the `sched_tick_timer` from their own `sys_timers_list` will the `sched_tick_timer` be actually deleted. This allows each CPU to switch thread, and the code is mainly included in [this PR](https://github.com/embox/embox/pull/3410)

## Things to notice

- When things happen in multiprocessor. Pay special attention to the timing of using `cpu_get_id` functions, which must be called with interrupt off and functions similar to `schedule` cannot be used in this area where interrupts are turned off. Otherwise, for exapmle, CPU0 will mistakenly think that it is CPU1 and access the data of CPU1 incorrectly.

- To be contiue...

