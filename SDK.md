# Making modules for POVR

If you want to make a module for the POVR Menu, you first need to understand what POVR version you are on, and if it supports modules. After you checked if it supports it, please note:

- Currently, every version of POVR that supports modules uses `Modules 1.0`, which means modules you make should work on any version of POVR that supports them.
- Modules run locally, and to do any action that uses multiple players, you need to use events
- Modules you plan to list on the invention store should be tagged with `#povrmodulev1` and should be consolidated into one circuit board, but can use rec room objects like SFX and audio players, which can connect to the main circuit board.
- Please DO NOT hook up circuits directly to the module port, and instead use a module manager or menu to activate that module to prevent issues from occurring
- Please DO NOT interface with different events already existing in the POVR menu as when you save your circuits as an invention the events will not work in other rooms.

To make a module, make a circuit board with a run input and any other inputs/outputs you need, and put the circuits you want to run when the module runs inside the circuit board. Usually, this is another menu, but it can be anything you want it to do. Then, hook up that run input to your module manager of choice, and your circuits should be up and running!

`TIP: Test your modules using a button or other easy to use input, as it will make your modules much easier to test when you are working on them!`