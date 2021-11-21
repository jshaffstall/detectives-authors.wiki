When you are not using variables, destinations are simple.  They either provide feedback to the Detective or take the Detective to another scene, or both.  When you are using variables, destinations can be more complex.

## Conditional Destinations

A given answer in a scene can use variable comparisons to choose which of many destinations gets used for that answer.  Destinations are evaluated in the order in which they're listed.  For example, in a scene where the Detective is choosing to go to the lunch room at a local high school, a time variable could be keeping track of the time of day.  If the time of day is noon, a destination could be used which takes the Detective to the busy lunch room scene.  Otherwise a destination could take them to the deserted lunch room scene.

Only one destination will ever be selected, the first one whose variable comparison evaluates to True.

## Setting Variables

Destinations can also set the value of variables when that destination is used.  This allows you to remember important choices (did the Detective give the beggar a coin?) or to track things like the time of day, or the number of scenes they've seen, etc.

When setting a variable, there are several options.

* Set the variable to a given constant you type in (e.g. set TimeOfDay to 08:00).  This works for all variable types.
* Set the variable to the answer the Detective typed in.  This works for string and number types, although they have to type in the actual number for number types (e.g. "20", not "twenty").
* Toggle the value of a flag variable.  If the variable was False, it becomes True, and vice versa.
* Add or subtract a value from a number or time variable.  In the case of number variables, the value you add or subtract could be the answer the Detective typed in as the answer.

Note that variables are changed when a destination is chosen, before the feedback for the destination is displayed to the user.  So any variables you change are at their new values when the feedback is displayed.