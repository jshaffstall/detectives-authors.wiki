This page assumes you have an understanding of [Variables](https://github.com/jshaffstall/detectives-authors/wiki/Variables).  Review the Variables page if you do not.

## Avoiding Extra Blank Lines

Using **[ifvar]** you can cause blocks of content to display or not depending on the value of a variable.  When you use this technique, it's easy to get extra blank lines when you don't want them.  Consider the following block.

```
You enter the room and see a stone well.

[ifvar name="TookGoblet" value="False"]On the lip of the well sits a golden goblet.[/ifvar]

[ifvar name="KilledGoblin"]The body of the dead goblin lies against the wall.[/ifvar]

[ifvar name="KilledGoblin" value="False"]The goblin still gibbers in its corner.[/ifvar]

A door on the far wall leads out.
```

This is formatted in a way that looks good for an author trying to read it.  But, when we generate a display for a Detective each of those ifvar blocks will be displayed or not depending on the value of variables.  Let's say that TookGoblet is False, and KilledGoblin is True.

```
You enter the room and see a stone well.

On the lip of the well sits a golden goblet.

The body of the dead goblin lies against the wall.



A door on the far wall leads out.
```

Notice how we have extra blank lines.  The ifvar block itself was not displayed, but the end of lines outside of it still were.  To avoid this, you have to put extra lines inside the ifvar blocks, e.g.:

```
You enter the room and see a stone well.[ifvar name="TookGoblet" value="False"]

On the lip of the well sits a golden goblet.[/ifvar][ifvar name="KilledGoblin"]

The body of the dead goblin lies against the wall.[/ifvar][ifvar name="KilledGoblin" value="False"]

The goblin still gibbers in its corner.[/ifvar]

A door on the far wall leads out.
```

That way the blank lines inside the ifvar blocks will be suppressed when the ifvar block is not displayed.  

## Nesting Conditional Displays

You can also nest ifvar blocks.  Let's say the goblin is happy if you did not take the goblet, and angry if you did.

```
[ifvar name="KilledGoblin" value="False"]

[ifvar name="TookGoblet" value="False"]

The goblin gibbers in its corner, happy enough but looking suspiciously at you if you get near the goblet.[/ifvar]

[ifvar name="TookGoblet"]The goblin gibbers in its corner, clearly still angry that you took the goblet.[/ifvar]

[/ifvar]
```

You can get some fairly sophisticated behavior out of this.  Just keep track of closing each ifvar block in the appropriate spot.  It might help to initially put them all on separate lines, as above, and collapse them once you're sure the logic is working.

## Using Numbers instead of Flags

Flags make sense when you have an either/or situation, but sometimes you can end up with multiple Flags trying to control a particular sequence of events.  For example, say that an option should not appear until the Detective has talked to a particular person.  You might have a flag for that.  But then we want the option to disappear once the Detective has done something else.  We can only make answer visibility conditional on a single variable, so instead of using flags we could use a number.

The number could be set to 0 at first.  When the Detective talks to the person, we add 1 to the variable.  The extra option becomes visible when the variable is 1.  When the Detective takes the action that should make the extra option disappear, we add 1 to the variable again.  Arbitrarily long sequences can be strung together with a single number variable, as long as each option only shows once the previous option is gone.