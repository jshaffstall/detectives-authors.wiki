Each scene has zero or more possible answers, along with a possible default answer. 

## What's an answer?

An answer is:

1) One or more pieces of text
2) An optional condition that tells when this answer is visible
3) One or more destinations associated with the answer

### Pieces of text

The pieces of text are the things the Detective types in (or chooses from in the case of multiple choice scenes).  They don't need to just be a single word, although if you are asking the Detective to type them in they should be as straightforward as possible.  

Answers do not support BBCode!  The answer text must match exactly, and BBCode changes text based on the contents of variables.

### Optional Condition

For multiple choice scenes, you may want to hide certain answers until a condition is met.  Any single variable can be used to say when an answer will be visible.

### Destinations

A destination is what allows you to provide feedback to the Detective and transition to other scenes.  A single destination can have optional feedback text that displays to the Detective when they enter that answer, and can have an optional next scene to transition to when they enter that answer.  

## The Default Answer

You can provide a default answer that takes place when the answer the Detective enters matches none of the other answers you provided.  This only makes sense for text scenes.  The default answer has all the same options as a regular answer, except you don't provide any actual pieces of text the Detective must match.