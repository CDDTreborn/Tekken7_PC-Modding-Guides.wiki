# Materials that have colorable MI on the SK

CI_Example01
- SK_Example01
- - MI_ExampleA
- - Color01 = Beige / Colorable
- - Color02 = White / Colorable
- - Color03 = Red / Non-Colorable

- MI_ExampleB
- - Color01 = Red / Non-Colorable
- - Color02 = Pink / Colorable
- - Color03 = Lavender / Colorable
- - Color04 = Magenta / Non-Colorable

# Customization Item for the SK

CCI_Example01
- CI_Example01
- Item Colors
- - 0 (This is where to assign first MI you want to use)
- - - Material Instance Overide: MI_ExampleA (Find and select the MI you want to use)
- - - Location Name: MI_ExampleA (This needs to be the name of the MI you selected)
- - - Instance Colors (This is where you will establish default colors)
- - - - 0 (0-3 correspond to Color01 - Color04. You can set this color  easily by copy/pasta the hex code from your material for Color01. In this example the hex F7D1A6FF)
- - - - - R (You can also set the RGBA channels manually)
- - - - - G ""
- - - - - B ""
- - - - - A ""
- - - - 1 (Repeat for each of the colors you are using. If a color is not checked for use in the MI it won't be used here so just make it 
 default. In this example the hex FFFFFFFF)
- - - - - R 1.0 (You can use the decimal values of the channels as well)
- - - - - G 1.0
- - - - - B 1.0
- - - - - A 1.0 
- - - - 2 (Hex FF0000FF)
- - - Color Indices (These determine if the Color is colorable and what color slot will control it. Private means non-colorable. The following is filled out in accordance with the example setup)
- - - - 0 - Index 0
- - - - 1 - Index 1
- - - - 2 - Index Private

# So far the CCI is telling the game to overide the MI parameters for the identified material and that Color01 and Color02 are colorable and to be  controlled by color slots 1 and 2 respectively. Color03 will be the same as identified here and be non-colorable.

Repeat this process for the next MI. I'm not going to put the Instance Color breakdown and just show the Color Indices
- - - Instance Colors
- - - - 0 Hex FF0000FF
- - - - 1 Hex FFA4B6FF
- - - - 2 Hex B4B7FFFF
- - - - 3 Hex F54486FF

(For MI_ExampleB)

- - - Color Indices
- - - - 0 - Index Private
- - - - 1 - Index 2
- - - - 2 - Index 3
- - - - 3 - Index Private

# Once all the MIs are setup you can now set up the Color Index. This is the default colors that you see in customization mode for each of the color slots. Assign the color for the Index the same as the Color used in the MI.

For example:

- Index Colors
- - 0 - Hex Code: F7D1A6FF (This corresponds to MI_ExampleA, Color01, 
which was assigned as Index 0)
- - 1 - Hex Code: FFFFFFFF (This corresponds to MI_ExampleA, Color02, 
which was assigned as Index 1)
- - 2 - Hex Code: FFA4B6FF (This corresponds to MI_ExampleB, Color02, 
which was assigned as Index 2)
- - 3 - Hex Code: B4B7FFFF (This corresponds to MI_ExampleB, Color03, 
which was assigned as Index 3)

The other things don't need to be filled out. 