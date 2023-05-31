# VSCode STM32F7DISCOVERY

* Install marus25.cortex-debug extension:

![](https://raw.githubusercontent.com/wiki/embox/embox/images/vscode/vscode-cortex-debug.png)

* Modify .vscode/launch.json like this:

```json
{
  "configurations": [
    {
      "version": "0.2.0",
      "configurations": [
        {
          "type": "cortex-debug",
          "request": "launch",
          "name": "Debug (OpenOCD)",
          "servertype": "openocd",
          "cwd": "${workspaceRoot}",
          "runToMain": false,
          "breakAfterReset": true,
          "executable": "build/base/bin/embox",
          "gdbPath": "/usr/bin/gdb-multiarch",
          "configFiles": [
            "interface/stlink-v2-1.cfg",
            "/usr/share/openocd/scripts/board/stm32f769i-disco.cfg"
          ]
        }
      ]
    }
  ]
}
```

* Power on the board

* <kbd>shift</kbd>+<kbd>command</kbd>+<kbd>p</kbd> then type `Debug: Start Debugging`
