A scene can be a Text scene, a Multiple Choice scene, or a Final scene.

## Text Scenes

A text scene is one where the Detective must type in an answer to continue.  Answers are compared exactly, normally ignoring case.  So if the scene calls for the Detective to type in the answer to "What is 12 minus 9?" and they type in "three", that will only match if the author used "three" as an answer along with "3".  

## Multiple Choice Scenes

A multiple choice scene displays all the possible answers for the scene as a series of radio buttons and the Detective has to choose one of those answers.  This is suitable for traditional choose-your-own adventures.

## Final Scenes

A final scene is the end of the story.  A story can have many final scenes, with different choices leading to each.  At a final scene the Detective gets the option to restart the mystery from the beginning.

## Combination Dial Scenes

This provides the Detective with a combination dial lock into which they must enter the right combination.  You provide answers as normal.  Some of those answers are encoded combinations, and others are not.  The ones that are not combinations will be displayed in a multiple choice format.

Combinations are encoded into answers using something like **CD:L20R10L35**.  The CD: prefix tells the platform this particular answer is a legal combination.  You can have as many legal combinations in the same scene as you like.  

Note that if you do not have any **CD:** prefixed answers visible (they are hidden by variable conditions) then the lock dial mechanism will not show.  Only the multiple choice answers will show.  This allows you to hide the lock dial mechanism after it has been opened.