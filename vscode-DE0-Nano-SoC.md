# VSCode DE0-Nano-SoC

* Install ms-vscode.cpptools extension:

![](https://raw.githubusercontent.com/wiki/embox/embox/images/vscode/vscode-c-cpp.png)

* Modify .vscode/launch.json like this:

```json
{
  "configurations": [
    {
      "version": "0.2.0",
      "configurations": [
        {
          "name": "Debug (de0-nano-soc)",
          "type": "cppdbg",
          "request": "launch",
          "program": "${workspaceFolder}/build/base/bin/embox",
          "cwd": "${workspaceFolder}",
          "externalConsole": false,
          "stopAtEntry": true,
          "args": [],
          "environment": [],
          "MIMode": "gdb",
          "miDebuggerPath": "/usr/bin/gdb-multiarch",
          "miDebuggerServerAddress": "192.168.2.2:3333",
          "targetArchitecture": "arm",
          "setupCommands": [
            {
              "description": "Enable pretty-printing for gdb",
              "text": "-enable-pretty-printing",
              "ignoreFailures": false
            }
          ]
        }
      ]
    }
  ]
}
```

* Add the following modules to mods.conf:

```
include embox.arch.arm.armlib.gdbstub
include embox.cmd.gdbserver
```

* Build and Run Embox

* Start gdbserver:

```
root@embox:/#gdbserver 192.168.2.2:3333 tish
Listening on port 3333
```

* <kbd>shift</kbd>+<kbd>command</kbd>+<kbd>p</kbd> then type `Debug: Start Debugging`
