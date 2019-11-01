It's required to setup TEST_EMBOX_ROOT environment variable point to Embox root directory

```export TEST_EMBOX_ROOT=~/git/embox```

1. Run Embox in a separate console with of scripts/autotest/run_scripts/. For example:
   ```
    ./scripts/autotest/run_scripts/run_qemu_default.sh
   ```
2. Then in another console run test
    * Get list of available tests:
    ```
      $ ./scripts/autotest/run.sh -h
        Usage: ./scripts/autotest/run.sh <testsuite> <test cases>
        You can 'export TEST_PRINT_ALL=true' to make tests echo to console
      $ ./scripts/autotest/run.sh 
        Available testsuites:
        block_dev fs-devfs fs-nfs fs-ramfs fs-vfat net
      $ ./scripts/autotest/run.sh fs-ramfs
        Available testcases for testsuite fs-ramfs:
        cd dd echo pwd touch
    ```
    * Apply config for test:
    ```
      source ./scripts/autotest/configs/default.sh
    ```
    * Run the test:
    ```
      $ ./scripts/autotest/run.sh fs-ramfs echo
    ```

This test will be connected to Embox through TELNET and execute `scripts/autotest/testsuite/fs-ramfs/echo/test.exp`
