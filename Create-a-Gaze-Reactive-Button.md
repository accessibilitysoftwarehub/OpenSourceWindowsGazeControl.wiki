### Creating a gaze reactive button

To create a gaze reactive button create a panel 4,5 bigger than the button will be (54,55 panel for a 50,50 button) then add the new button in it.

Go to the behaviour map for the form the button was put on.

e.g.

Settings.BehavMap.cs

Create a new OnClick method for the new button.

e.g.

`private void OnBtnNewButton_Click(object sender, GazeAwareEventArgs e)`
`{`
   `if (e.HasGaze) btnNewButton.PerformClick();`
`}`

In the connectBehaveMap method add the new button and link it with an onClick method.

e.g.

`bhavSettingMap.Add(btnNewButton, new GazeAwareBehavior(OnBtnNewButton_Click) { DelayMilliseconds = buttonClickDelay });`

Add the buttons panel with

`bhavSettingMap.Add(pnlNewButton, new GazeAwareBehavior(OnGazeChangeBTColour));`

![Add Gaze Button](https://i.imgur.com/AKDvxdS.jpg)
