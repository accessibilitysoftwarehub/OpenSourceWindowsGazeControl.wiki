To start off we need to make 2 new forms.  
![forms image](https://i.imgur.com/mYhw9DU.png)  
for the second form name is the same as the first one but add ".BehavMap" at the end  
example: form1.cs and form1.BehavMap.cs  
_Note: If you get a designer.cs in your BehavMap. Delete it as it will cause errors_
  
**in the original form**  
reference "EyeXFramework.Forms"  
add the private static variable "FormsEyeXHost eyeXHost"  
and add a parameter for it in the constructor and initialize the variable with the passed in argument.  
![NewPageInstruction1](https://i.imgur.com/sLLugt6.png)  
Open the designer .cs and scroll all the way down to the bottom
add this line "private EyeXFramework.Forms.BehaviorMap bhavFORMMap;" rename it however you like.  
![DesignerVariable](https://i.imgur.com/4a78TOK.png)  
  
**in the BehavMap**  
reference "EyeXFramework.Forms"  
delete the constructor  
and add these line of code  
`  
        int buttonClickDelay = 500;

        private void connectBehaveMap()
        {
            eyeXHost.Connect(bhavFORMMap);
            connectBehaveMap();
            setupMap();
            setupErrorWindowMap();
        }

        private void setupMap()
        {
            
        }

        private void setupFORMMap()
        {
            
        }

        //toggle border on and off on gaze to gaze to give feed back.
        private void OnGazeChangeBTColour(object s, GazeAwareEventArgs e)
        {
            var sentButton = s as Panel;
            if (sentButton != null)
            {
                sentButton.BackColor = (e.HasGaze) ? Color.Red : Color.Black;
            }
        }
`  
![BhavMap](https://i.imgur.com/bxfmupS.png)  
replace "bhavFORMMap" and "setupFORMMap()" with what you named your variable after.  

the setupMap() is typically used for controls that are persistent throughout the form.  
The setupFORMMAP() is used for different panels in order to make the code cleaner, having a different setup method for different panels.  
The OnGazeChangeBTColour changes the backcolor of the button currently being looked at. 

**In the bhavMapDesigner**  
open the initializecomponent method and you should add this line near the top  
`this.bhavErrorWindowMap = new EyeXFramework.Forms.BehaviorMap(this.components);`  
resulting in the to something looking like  
`this.components = new System.ComponentModel.Container();
            System.ComponentModel.ComponentResourceManager resources = new System.ComponentModel.ComponentResourceManager(typeof(ErrorWindow));  
            this.bhavErrorWindowMap = new EyeXFramework.Forms.BehaviorMap(this.components);`