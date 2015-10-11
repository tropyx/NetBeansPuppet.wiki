Puppet files (extension `.pp`) are recognized by the IDE and get a distinct icon in the Projects view. When opened in the editor,
the editor tab title contains both the file name and the Puppet module/project name
to for easier tab navigation. You will always know what `init.pp` you are looking at.
![editor tabs](editortabs.png)

## Coloring

The content of the Puppet `.pp` files is properly colored. You can customize your coloring in Tools/Options/Editor dialog.
![coloring](coloring.png)

## Highlighting

**New in unreleased version**
When editor cursor is placed on a variable, all other occurrences of the the variable are highlighted in the document, including those within strings.
![highlight](highlight.png)

## Hyperlinking

You can navigate your sources using the hyperlink gesture (`CTRL-Click` or `CMD-Click`) on certain elements in the Puppet files.

To reach any template files directly from the Puppet file, just click on the string value within the `template()` function.
![hyperlink template](hyperlink-template.png)

To reach any other Puppet file referenced from the current one, click on it's identifier.
![hyperlink class](hyperlink-class.png)

To reach definition of a variable, hyper click on it's definition. Works both on the variable element and when embedded in string elements.
Please note that if you hold `CTRL` or `CMD` without clicking, tooltip reveals possible value as defined in the originating file.
![hyperlink variable](hyperlink-variable.png)





