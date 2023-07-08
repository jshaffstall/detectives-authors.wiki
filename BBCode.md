The content of the scene is written in a markup language called BBCode.  Not all BBCode tags are supported, so consider this documentation the entire set of supported tags.  If you know BBCode and have a tag you think would be helpful, talk to Jay about adding support for it.

BBCode is also supported in destination feedback and in hints.  A limited subset is supported in the mystery welcome message (anything that doesn't require mystery variables or media objects).

## BBCode Syntax

Most BBCode tags are similar to HTML tags, where there's a start tag and an end tag.  For example, to make text bold, use the b tag: [b]This would be bold text[/b]

### Text Formatting Tags

**[b]This is bold text[/b]** - standard bold  
**[i]This is italicized text[/i]** - standard italics  
**[u]This is underlined text[/u]** - standard underline  
**[s]This is strikethrough text[/s]** - strikethrough  
**[color=green]This is green text[/color]** - any HTML color name should work  
**[color=#00FF00]This is pure green[/color]** - RGB hex codes if none of the color names are quite right  
**This is a [sup]superscript[/sup]** - superscripts  
**This is a [sub]subscript[/sub]** - subscripts  

**[font=courier]This is in courier font[/font]** - Use any standard font supported by web browsers  

### Quotes or No Quotes?

When passing arguments to tags, you need double quotes around an argument only if the argument has an embedded space in it.  You can use quotes anytime, but can safely leave them off if there are no embedded spaces.

Do not use single quotes!

### Text Justification

**[center]This is centered text[/center]**  
**[right]This is right justified text[/right]**  
**[quote]This text is indented with a marker on the side[/quote]**  

Justified text always shows on its own line, even if  you have it embedded inside of other content.

### Font Size

If you want text to be a particular size, surround it with the size tag (the number is the pixel size for the font):

**[size=32]Text to display in that size[/size]**  

### Google Web Fonts

**[gfont=font name]Text to display in that font[/font]**  

Get the font name from Google Web Fonts. You want the name of the font as shown in the embedded version or the CSS rules. For example, to get the font Indie Flower, you could use the name Indie Flower or the name Indie+Flower.

### Tables

You can use the basic table tags to lay things out in a grid format. Here's a sample:

**[table style="width: 50%"]** - starts the table, style can be any CSS styles that would apply to a table  
**[tr][th]Heading 1[/th][th]Heading 2[/th][/tr]** - a table header row  
**[tr][td]Some value[/td][td]Value[/td][/tr]** - a table row that isn't a header row  
**[/table]** - ends the table  

Note that the style attribute can be used on any of the table related tags.  The colspan attribute can also be used on td and th tags.

### Detective Specific BBCode Tags

Every Detective has a title, first name, and possibly a last name.  If you want to use those names in the mystery, use these tags (note there are no ending tags for these):

**[name]** - inserts the full name of the Detective, e.g. Title First Last  
**[name=first]** - inserts the first name of the Detective  
**[name=last]** - inserts the last name of the Detective  
**[name=title]** - inserts the title of the Detective (e.g. Mr, Miss, Detective)  

Avoid using just the Title and First Name together. "Detective Nancy" doesn't sound nearly as good as "Detective Drew."

### Detective Pronouns

Detectives will have pronouns associated with them.  You can use those pronouns in stories in whatever way you want.  One interesting option is when you write a story with a main character who is not the Detective, but whose pronouns match the Detective (so the Detective can more easily identify with the character).  

To use Detective pronouns, use these BBCode tags.  The Detective's custom pronoun will be used instead. 

**[they]** - They walked to the store  
**[them]** - The officer pointed at them  
**[their]** - Their arm caught on the tree branch  
**[theirs]** - The officer realized the gun was theirs  
**[themself]** - They think highly of themself  

Add the c parameter to the tag to capitalize the first letter of the pronoun, e.g. **[they c]**.

To handle the situation where singular/plural might be confusing (e.g. he walks but they walk) you can include the singular and plural versions of the verbs following the pronoun, e.g.:

When **[they walks walk]** to the store - When they walk to the store  
When **[they walks walk]** to the store - When he walks to the store  

The first word (the singular version) will be used if the Detective pronoun is anything but they. The second word (the plural version) will be used if the Detective pronoun is they. This feature only works for **[they]**.

If you are also capitalizing the pronoun, include the verbs after the c flag:

**[they c walks walk]** to the store - They walk to the store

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

## Mystery Variables

You can display a variable by using the var tag. Whatever is contained in that variable will be displayed in that spot. If what you are displaying is a Time variable, you can add the optional ampm attribute to display the time in AM/PM format instead of 24 hour format.

**[var name="Pet Name"]**  
**[var name=TimeOfDay ampm]**  

If the variable in question is a String, any BBCode in it will be processed before it is displayed.

### Conditionally Displaying Content

You can conditionally display a block of BBCode by surrounding it with ifvar tags. 

**[ifvar name="Has Pet"]What a lovely pet[/ifvar]**  
**[ifvar name="Pet Name" value="Spot"]What a traditional name![/ifvar]**  
**[ifvar name="Pet Name" value="Spot" op="ne"]What a non-traditional name![/ifvar]**  
**[ifvar name="Tries" value="5" op="lt"]Don't give up yet, maybe try again?[/ifvar]**  

The value attribute defaults to "True", so you can leave it out when trying to display something if a flag variable is True.

The operation (the op attribute) defaults to eq.

You can safely nest multiple ifvar blocks inside each other.

