Version 2 of Zune Minesweeper supports custom skins. To add a custom skin of your own, follow these instructions:

1. Pick a name for your skin. Open the Zune Minesweeper solution in Visual C# and go to the solution explorer. Right-click on the folder "Content" and say "Add New Folder". Name this folder with the name of your skin.
2. Recreate the folder hierarchy of the "Classic" folder in your skin's folder by saying "Add New Folder". Your skin's folder should now include the following folders:
    * Borders
    * Faces
    * Fonts
    * Menu
    * Numbers
    * Tiles
3. Looking at the files in "Classic", add an image of the same size for each item in classic. These are the images that compose your skin. Once you have created every image you will need for your skin, you can add them to the folders in the solution explorer by right-clicking and saying "Add Existing Item...".
4. To add fonts to your skin, right-click and say "Add New Item...", and from the options choose Sprite Font. Edit the .spritefont file to use your font. You must include the following spritefont files:
    * header. I use size 28 for this font.
    * normal. I use size 24 for this font.
    * small. I use size 11 for this font.
5. Once you have all the files finished and added to the solution, you must add your skin to the game. To do this, go to [line 112 of "Game1.cs"](../blob/v2.0/Minesweeper/Game1.cs#L112-L124). You will find the code under "LoadContent()". It will look like this:
``` c#
protected override void LoadContent()
{
   // Create a new SpriteBatch, which can be used to draw textures.
    spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    blank = Content.Load<Texture2D>("blank");
    skins.Add(new Skin("Classic", "Microsoft", Content, Color.Silver, Color.Black, Color.Gray, false, false));
    skins.Add(new Skin("Blue", "B.J. Miller", Content, new Color(98, 138, 192), new Color(34, 55, 85), new Color(137, 177, 231), true, true));
    skins.Add(new Skin("Black", "wizard7926", Content, Color.Black, Color.White, Color.Gray, false, false));
    if (selectedSkin > skins.Count - 1) selectedSkin = 0;
    s = skins[selectedSkin];
}
```

Under the line `skins.Add(new Skin("Black", "wizard7926", Content, Color.Black, Color.White, Color.Gray, false, false));` add this code:

`skins.Add(new Skin(name, creator, Content, background color, colored text color, uncolored text color, true / false, true / false));`

* name should be in quotation marks and is the name of your skin and the folder it is found in.
* creator should be in quotation marks and is your name.
* Content shouldn't be changed.
* background color, colored text color, and uncolored text color are all colors. To use a predefined color, you can say `Color.<insert color name here>`. To use a color from an [RGB color model](http://en.wikipedia.org/wiki/RGB_color_model), you can say `new Color(r, g, b)` where r, g, and b are the red, green, and blue values, respectively.
* The first true or false tells the game if your skin includes a special texture that will be shown behind menu items. If you would like to include such a texture, add a 212 x 36 image titled "item back" to the "Menu" folder and set this value to true. Otherwise, just set this value to false.
* The second true or false tells the game if your skin includes a special texture that will be shown behind the headers of menus. If you would like to include such a texture, add a 240 x 72 image titled "header back" to the "Menu" folder and set this value to true. Otherwise, just set this value to false.

Congratulations! Once you have deployed the new solution your skin will be included in the game. You can select it by going to the options menu.