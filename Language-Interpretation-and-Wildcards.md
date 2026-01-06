<img width="1514" height="578" alt="Language wildcard translations in Hindi" src="https://github.com/user-attachments/assets/51cd30c9-dc08-4e74-8f6f-35bd8b43d24c" />

# Important Note: Wildcards Must be Used with English Text

If you are running FooocusPlus in an alternative language, it displays the names of the wildcards and their contents in that language, as demonstrated in Hindi text above.

But if you are working in an alternate language, the prompt must be translated into English if you are going to use wildcards. If you try to insert wildcards into non-English text the wildcard name will simply be translated and it will not be processed as a wildcard.

<img width="511" height="333" alt="Language Wildcard Lines to Interpret" src="https://github.com/user-attachments/assets/7b37f9a9-5866-4250-89a2-ca155bdf7035" />

## Wildcard Interpretation Settings

But the interpretation of Wildcard Contents can take a significant amount of time. Under the Extras tab, the number of "Wildcard Lines to Interpret" is adjustable. If set to 0, none of the Wildcard Contents will be translated.

And this setting can be made semi-permanent by adjusting 

`"wildcard_lines_to_interpret": 50,`

in UserDir/config.txt. If this entry is not there it can be added manually, or simply delete config.txt to add the line automatically (backing up any changes you may have made to config.txt first).

<img width="539" height="351" alt="Language Wildcard Lines to Interpret in Config txt" src="https://github.com/user-attachments/assets/84fc224d-2f3f-46d7-8f26-d8acbdcebff8" />
