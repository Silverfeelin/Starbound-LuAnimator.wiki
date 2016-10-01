**This guide only covers dumping and packing your player file for Windows users, the process is very similar for OSX and Linux users.**

Once your animations are set up properly, you'll most likely want to make your character invisible. This guide covers just that.  
Note that these changes will make your character invisible permanently. It is highly recommended to make a new character

### Setting up the Batch files
I recommend using these batch files for some of the steps, though if you know how to work with the command line feel free to do it all by hand.

https://drive.google.com/file/d/0B_0CRbs5O9b-cDU4TXFyVTExRFE/view?usp=sharing

* Download and unpack the batch files somewhere.
 * The location doesn't matter, but I recommend placing them in your `player` folder for ease of access.
* Open both batch files in a text editor (I recommend NotePad++).
* In both batch files, change the file paths to match your own Starbound location.
 * Change `D:\Steam\steamapps\common\Starbound` in both files to your own Starbound folder path. You can most likely leave the rest of the path as it is.
* Save the files.

### Dumping your player file
* Select your character in-game.
* Quit the game.
* Sort the files in your `/storage/player` folder by modify date; you're looking for the most recently modified `.player` file.
* Drag this file on top of the `dump_versioned_json.bat` file. This will generate a new `.json` file with the same name.

### Editing your player file
* Open the generated `.json` player file in a text editor.
* <kbd>Ctrl+F</kbd> Look for the `identity` table.
* Change the values of all of the following parameters to match the below code.
 * The below code is just to show you the keys and values, it is **not** correct JSON and the code block should not be copied as a whole.

```json
"bodyDirectives" : "?multiply=00000000"
"emoteDirectives" : "?multiply=00000000"
"hairDirectives" : "?multiply=00000000"
"facialHairDirectives" : "?multiply=00000000"
"facialMaskDirectives" : "?multiply=00000000"
```

* Save the file.

### Packing your player file
* Drag the modified `.json` file on top of the `make_versioned_json.bat` file. This will overwrite the existing player file.
 * Make sure you haven't touched the file name.

&nbsp;

![](https://raw.githubusercontent.com/Silverfeelin/LuAnimator/master/readme/invisibleCharacter.png)