1. Run Embox in a separate console with of run_scripts/. For example:
```
./scripts/autotest/run_scripts/run_qemu_default.sh
```

2. Then in another console run test
   * Get list of available tests:
```
    $ ./run.sh -h
       Usage: ./run.sh <testsuite> <test cases>
    $ ./run.sh
      Available testsuites:
      fs net
    $ ./run.sh fs
      Availables testcase for testsuite fs:
      cd dd devfs echo pwd vfat
```
  * Apply config for test:
```
source configs/default.sh
```
  * Run the test:
```
    $ ./run.sh fs echo
```
