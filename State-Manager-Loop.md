The State Manager is the central control of the application.

First `UpdateState()` is called,

The current state is saved under `SystemFlags.currentstate`, the `UpdateState()` methods checks what state the program is in and acts accordingly.

If the state is:

* `SystemState.Wait`

It will check if `SystemFlags.actionButtonSelected` is true, or `SystemFlags.shortcutKeyPressed` is true.

If `SystemFlags.actionButtonSelected` is true, it will change the current state to `SystemState.ActionButtonSelected`.
If `SystemFlags.shortCutKeyPressed` is true, it will change the current state to `SystemState.Zooming`.