The content of the scene is written in a markup language called BBCode.  Not all BBCode tags are supported, so consider this documentation the entire set of supported tags.  If you know BBCode and have a tag you think would be helpful, talk to Jay about adding support for it.

BBCode is also supported in destination feedback and in the actual answer text for multiple choice scenes.

## BBCode Syntax

Most BBCode tags are similar to HTML tags, where there's a start tag and an end tag.  For example, to make text bold, use the b tag: [b]This would be bold text[/b]

## Supported BBCode Tags

See the [Python BBCode library tags list](https://bbcode.readthedocs.io/en/latest/tags.html) for the basic tags.

The following tags have been added specifically for mysteries.

### Detective Names

Every Detective has a title, first name, and possibly a last name.  If you want to use those names in the mystery, use these tags (note there are no ending tags for these):

**[name]** - inserts the full name of the Detective, e.g. Title First Last  
**[name=first]** - inserts the first name of the Detective  
**[name=last]** - inserts the last name of the Detective  
**[name=title]** - inserts the title of the Detective (e.g. Mr, Miss, Detective)  

Avoid using just the Title and First Name together. "Detective Nancy" doesn't sound nearly as good as "Detective Drew."

### Detective Pronouns

Every Detective also has a complete set of pronouns.  If you want to use those in a mystery (e.g. the main character is the Detective), use these tags:

**[they]** - They walked to the store  
**[them]** - The officer pointed at them  
**[their]** - Their arm caught on the tree branch  
**[theirs]** - The officer realized the gun was theirs  
**[themself]** - They think highly of themself  

During play those tags will be replaced with the Detective's actual pronouns.

Add the c parameter to the tag to capitalize the first letter of the pronoun, e.g. **[they c]**.

To handle the situation where singular/plural might be confusing (e.g. he walks but they walk) you can include the singular and plural versions of the verbs following the pronoun, e.g.:

When **[they walks walk]** to the store - When they walk to the store
When **[they walks walk]** to the store - When he walks to the store

The first word (the singular version) will be used if the Detective pronoun is anything but they. The second word (the plural version) will be used if the Detective pronoun is they. This feature only works for **[they]**.

If you are also capitalizing the pronoun, include the verbs after the c flag:

**[they c walks walk]** to the store - They walk to the store

### Google Web Fonts

**[gfont=font name]Text to display in that font[/font]**  

Get the font name from Google Web Fonts. You want the name of the font as shown in the embedded version or the CSS rules. For example, to get the font Indie Flower, you could use the name Indie Flower or the name Indie+Flower.

### Media Library Items

In the following, anytime a media id is called for, that's what you can copy from the media library.

**[img width="50%" height="50%" alt="Alt Text" title="Tooltip Text"]Media Id[/img]**  
The img tag can be used to include images that you've uploaded to the mystery's media library. All of the attributes are optional, but alt is recommended as it will display if the image cannot be displayed for some reason.

The width and height options are the standard HTML width and height, so 50% means 50% of the window's width. You can also use px to mean exact pixel measurements, so 50px is 50 pixels.  If you do not specify a value for width or height, the image's original dimensions are used.

Note that for best mobile display, width should always be set to 100% or less.  

**[bg="CSS options" media="media id" radius="10px"]Text to display in the background[/bg]**  
The bg tag can be used to set the background of a section of text. The CSS options may be anything that would appear in the background attribute in a CSS rule. The radius is optional, if present it will round the corners by the amount specified. Putting your entire message between the bg and /bg tags will give your entire message the given background.

**[mp3 autoplay]Media Id[/mp3]**  
The mp3 tag can be used to play MP3 files from the mystery media library only. The autoplay attribute is optional. The user will always be able to play and pause the audio manually.

**[link media="media id"]text to click on [/link]**  
The link tag can be used to link to media files that should be downloaded rather than viewed directly, such as a worksheet you want the user to print.

## Displaying Variables

You can display a variable by using the var tag. Whatever is contained in that variable will be displayed in that spot. If what you are displaying is a Time variable, you can add the optional ampm attribute to display the time in AM/PM format instead of 24 hour format.

**[var name="Pet Name"]**  
**[var name="TimeOfDay" ampm]**  

### Conditional Display

You can conditionally display a block of BBCode by surrounding it with ifvar tags. 

**[ifvar name="Has Pet"]What a lovely pet[/ifvar]**  
**[ifvar name="Pet Name" value="Spot"]What a traditional name![/ifvar]**  
**[ifvar name="Pet Name" value="Spot" op="ne"]What a non-traditional name![/ifvar]**  
**[ifvar name="Tries" value="5" op="lt"]Don't give up yet, maybe try again?[/ifvar]**  

The value attribute defaults to "True", so you can leave it out when trying to display something if a flag variable is True.

The operation (the op attribute) defaults to eq.

### Tables

You can use the basic table tags to lay things out in a grid format. Here's a sample:

**[table width="50%"]** - starts the table, width is optional but usually needed to make it look good
**[tr][th]Heading 1[/th][th]Heading 2[/th][/tr]** - a table header row
**[tr][td]Some value[/td][td]Value[/td][/tr]** - a table row that isn't a header row
**[/table]** - ends the table

Note that extra line breaks tend to sneak in with tables, so you may have to run the ones that don't display anything on the same line, e.g.:

[table width="50%"][tr][th]Heading 1[/th][th]Heading 2[/th][/tr] - a table header row
[tr][td]Some value[/td][td]Value[/td][/tr][/table]
