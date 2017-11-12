The State Manager is the central control of the application.

First `UpdateState()` is called,

The current state is saved under `SystemFlags.currentstate`, the `UpdateState()` methods checks what state the program is in and acts accordingly.

If the state is:

* `SystemState.Wait`

It will check if `SystemFlags.actionButtonSelected` is true, or `SystemFlags.shortcutKeyPressed` is true.

If `SystemFlags.actionButtonSelected` is true, it will change the current state to `SystemState.ActionButtonSelected`.
If `SystemFlags.shortCutKeyPressed` is true, it will change the current state to `SystemState.Zooming`.

* `SystemState.ActionButtonSelected`

If `SystemFlags.hasGaze` is true, it will change the current state to `SystemState.Zooming`.
If `SystemFlags.timeOut` is true, it will call `EnterWaitState()`, which changes the current state to `SystemFlags.Wait`.

* `SystemState.Zooming`

If the current action is `ActionToBePerformed.Scroll` is will instantly apply the scroll action and change the current state to `SystemState.ApplyAction`.
Otherwise it will change the current state to `SystemState.ZoomWait` to await a fixation.

* `SystemState.ZoomWait`

This state waits for a fixation, when a fixation is found `SystemFlags.hasGaze` is true and the state will change to `SystemState.ApplyAction`.
If there is no fixation and `SystemFlags.timeOut` is true, it will call `EnterWaitState()`, which changes the current state to `SystemFlags.Wait`.

* `SystemState.ScrollWait`

This is the state the program is in when scrolling, if `!SystemFlags.scrolling` is not true, it will enter the wait state

* `SystemState.ApplyAction`

This is the state that will actually do an action, it will set the appropriate flags and then enter the wait state.
