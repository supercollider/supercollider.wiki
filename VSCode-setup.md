[Visual Studio Code](https://code.visualstudio.com/) is a proprietary multi-platform editor with support for many languages and projects through its plugin architecture.

This guide will show how to use the included config files of the repository to setup VSCode for auto-complete and Code-navigation, building and debugging.
This provides a full setup to contribute easily to the C++ codebase of SuperCollider.

> This guide is primarily guided towards Linux and macOS users, but it can also be used as a starting point for Windows users (please edit the page if you can add some necessary knowledge for the Windows setup).

## Setup

This guide assumes that

* VSCode is installed
* SuperCollider git repository has been cloned to a local directory (e.g. `~/git/supercollider`). Please check if it has been cloned recursively, as otherwise the build process will fail.
  > The repository needs to include the commit https://github.com/supercollider/supercollider/commit/2a84e685efe65714ed2f53b4ebd28bff3934b628 , which is included from 3.14 onwards
* All build dependencies for SuperCollider are present on the system (see respective `README` for the used platform)

## Open VSCode and setup extensions

Navigate to the local SuperCollider repository in a terminal and open VSCode in this location

```shell
cd ~/git/supercollider  # path of your local SuperCollider repository
code .
```

Afterwards the following tooltip should appear in the bottom right corner on which _Install_ should be clicked.

![image](https://github.com/user-attachments/assets/5bc40c19-dede-4dee-a193-0d5dbd02cfa4)

The extensions that will be installed are tracked via https://github.com/supercollider/supercollider/blob/develop/.vscode/extensions.json

> If this tooltip does not appear the system may have already all the necessary extensions installed.
> It is possible to check this manually by navigating to the _Extensions_ tab on the left panel and search for `@recommended` extensions

## Configure the build

> If a `build` directory is already present it is advised to delete it in order to start with a clean config

In order to provide the IDE some understanding of the relation of the source code files it is necessary to configure the build using CMake.
By default, VSCode will write all the build files into the `build` directory.

Open the command palette (via ctrl-shift-p on linux or cmd-shift-p on macOS) and search for the `CMake: Configure` command and run it

![image](https://github.com/user-attachments/assets/2652ca08-0037-42dd-b9f9-a71886bb57e9)

> In order to set  custom build flags (e.g. `-DSUPERNOVA=OFF`) use [`cmake.configureSettings`](https://vector-of-bool.github.io/docs/vscode-cmake-tools/settings.html#cmake-configuresettings) `.vscode/settings.json` e.g.
> 
> ```json
> {
>   "cmake.configureSettings": {
>     "SUPERNOVA": "OFF"
>   }
> }

Afterwards code-navigation and code-completion should be available for the C++ codebase.
See VSCode docs on how this works.

![image](https://github.com/user-attachments/assets/b153f592-9a26-4337-bfba-bb77ebcb99f4)


## Build via VSCode

To build e.g. _scsynth_ open the command palette and search for _CMake: Build target_

![image](https://github.com/user-attachments/assets/2818e48d-4acd-412f-9540-2de0c8e215d0)

Press enter and search or select for scsynth as a target

![image](https://github.com/user-attachments/assets/835e7c5a-a2a4-44d6-a73d-c467b8625f64)

## Debug via VSCode

Use the command `CMake: Set launch/debug target` to configure which CMake target should be debugged - choose e.g. scsynth.

![image](https://github.com/user-attachments/assets/e871662d-a786-49fe-906d-7b71f027ceae)

Set a break point for the application, e.g. within the function `scsynth_main` of `server/scsynth/scsynth_main.cpp`, by creating a red dot to the left of the line number.

![image](https://github.com/user-attachments/assets/8df2eef4-9c92-43af-b1c8-631135e22290)

Use the _Launch debugger for selected target_ button with a bug-icon on the bottom panel to trigger a Debug build and launch the debugger.

![image](https://github.com/user-attachments/assets/e2b0afd6-f6f8-47e5-957c-f798c7d40a4b)

If everything worked, the debugger will stop at the break point and it is possible to inspect the variables, stack frames, threads etc...

![image](https://github.com/user-attachments/assets/819897ba-61de-4660-8c3d-d4891e3a33d8)

CLI arguments that should be passed to the current target can be specified in the `.vscode/settings.json` file via e.g.

```json
{
  "cmake.debugConfig": {
    "args": ["-h"]
  }
}
```

> Currently it seems that using the provided _Run and Debug_ targets via `launch.json` are not working as expected, but they seem superfluous at the moment.
