# VSCode ARM QEMU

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
          "name": "Debug (arm-qemu)",
          "type": "cppdbg",
          "request": "launch",
          "program": "${workspaceFolder}/build/base/bin/embox",
          "cwd": "${workspaceFolder}",
          "externalConsole": false,
          "stopAtEntry": false,
          "args": [],
          "environment": [],
          "MIMode": "gdb",
          "miDebuggerPath": "/usr/bin/gdb-multiarch",
          "miDebuggerServerAddress": "localhost:1234",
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

* Modify .vscode/tasks.json like this (change \<PASSWORD\> to your password):

```json
{
  "version": "2.0.0",
  "problemMatcher": [],
  "tasks": [
    {
      "type": "shell",
      "label": "Debug",
      "command": "",
      "dependsOrder": "parallel",
      "dependsOn": [
        "run debug script",
        "start debugging",
      ]
    },
    {
      "type": "shell",
      "label": "run debug script",
      "command": "echo <PASSWORD> | sudo -S echo && ./scripts/qemu/auto_qemu -s -S",
      "presentation": {
        "focus": true,
        "clear": true
      }
    },
    {
      "type": "process",
      "label": "start debugging",
      "command": "${command:workbench.action.debug.start}",
    }
  ]
}
```

* <kbd>shift</kbd>+<kbd>command</kbd>+<kbd>p</kbd> then type `Tasks: Run Task` then type `Debug`
