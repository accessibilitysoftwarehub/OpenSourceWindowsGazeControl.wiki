## General Information
**Name:** CustomFixationDataStream

**Description:** Custom fixation datastream, Monitors stream of XY coordinates of a users gaze, and from this data calculates the standard deviation variance from the gaze average. It then raises appropriate events when the users gaze is moving less than a specified threshold.

**Purpose:**  Tracks eye locations and raises flag when focus has been in a certain place for too long.

**Full Description:** The Fixation stream has a list of eye locations. the statemanager is constantly sending in the eye location to the list then an algorithm is calculating the average location. If this location remains basically the same  
**Note:**

## Method Descriptions