
<img width="539" height="643" alt="Language Wildcard File" src="https://github.com/user-attachments/assets/9452606d-eff1-4aea-86ff-69c80d84900d" />

# What is a Wildcard?

Wildcards are text files used by FooocusPlus to add randomness to a prompt. The example above shows the contents of the handheld Wildcard. Each line in a wildcard file represents a possible entry that will be inserted at random. Wildcards are placed into the prompt by surrounding the wildcard name with two underscores on either side. For example:

> The Empress holds a small **\_\_handheld\_\_** delicately in her hand while looking over the balcony.

During the generation process a random line from the **handheld** wildcard will be inserted into the prompt, for example:

> The Empress holds a small **musical instrument** delicately in her hand while looking over the balcony.

<img width="1518" height="553" alt="Language wildcards in English" src="https://github.com/user-attachments/assets/00eee1c1-fcb7-4afb-8c9b-a119933c505f" />

## The FooocusPlus Wildcard Display

As shown in the attachment above, FooocusPlus displays all available wildcards in the Wildcard accordion panel. If you select a particular wildcard - "handheld" in this case - it inserts it into the prompt and also displays all its possible entries in the Wildcard Contents panel.

If you are running FooocusPlus in an alternative language, it interprets the names of the wildcards and their contents, as shown in Hindi below.

### Important Note: Wildcards Must be Used with English Text

If you are working in an alternate language, the prompt should be translated into English before inserting the wildcards. If you try to insert wildcards into non-English text the wildcard name will simply be translated and it will not be processed as a wildcard.

<img width="1514" height="578" alt="Language wildcard translations in Hindi" src="https://github.com/user-attachments/assets/51cd30c9-dc08-4e74-8f6f-35bd8b43d24c" />

## Wildcard Interpretation Settings

But the interpretation of Wildcard Contents can take a significant amount of time. Under the Extras tab, the number of "Wildcard Lines to Interpret" is adjustable. If set to 0, none of the Wildcard Contents will be translated.

<img width="511" height="333" alt="Language Wildcard Lines to Interpret" src="https://github.com/user-attachments/assets/7b37f9a9-5866-4250-89a2-ca155bdf7035" />

And this setting can be made semi-permanent by adjusting 

`"wildcard_lines_to_interpret": 50,`

in UserDir/config.txt. If this entry is not there it can be added manually, or simply delete config.txt to add the line automatically (backing up any changes you may have made to config.txt first).

<img width="539" height="351" alt="Language Wildcard Lines to Interpret in Config txt" src="https://github.com/user-attachments/assets/84fc224d-2f3f-46d7-8f26-d8acbdcebff8" />
