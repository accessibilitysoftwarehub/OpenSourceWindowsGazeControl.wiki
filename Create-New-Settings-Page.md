### Add new page to settings
Each page in settings is a panel. To create a new page add a new panel and place all the page's content inside.

### Showing settings panel
To show a settings panel hide the current shown panel, set shownPanel as the panel to be shown and show shownPanel.

e.g.

`shownPanel.Hide();`

`shownPanel = pnlToShow;`

`shownPanel.Show();`

If using the navigation buttons at the top use ChangeButtonColor, pass in the selected button and set it to true, true. 

Pass all other navigation buttons to ChangeButtonColor and set them to false, true. This will highlight the selected navigation button.

e.g.

`changeButtonColor(btnSelectedButton, true, true);`

`changeButtonColor(btnOtherNavButton, false, true);`

![show settings](https://i.imgur.com/8ux7Y46.jpg)