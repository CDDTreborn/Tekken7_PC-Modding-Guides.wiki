# Objective:

- Swap any stage (in-game/mod) to Warm-up, Customization 1 and 2.

## Example:

_A: Howard Estate Stage to replace B: Warm-up Stage_

## Step 1:

Identify the stage number you want the new stage to replace and if an in-game stage the number for that stage. A list of the stage numbers can be found [here](https://github.com/CDDTreborn/Tekken7_PC-Modding-Guides/wiki/Tekken-7-Basic-Modding-Information)

_A: Howard Estate: stg23_

_B: Warm-Up Stage: stg22_

## Step 2: (if using a modded stage skip to ##)

With umodel or fmodel extract the umaps you want to use for your desired stage. Maps are found here: **_Game/Content/Maps/_**

Grab all of the umaps that exist for the stage: debug, demo, effect, edit, geom, light, lightstatic, mob, reload, and sound. Typically debug, demo, and edit don't have much valuable info; however, it doesn't hurt and modded stages may use custom maps with those names.

Umodel:

    Select the umap

    Go to "Tools" at the bottom then select "Save Selected package"

    Identify the destination folder and hit "OK"

![image](https://github.com/CDDTreborn/Tekken7_PC-Modding-Guides/assets/67129479/cd81864e-ba73-483b-ab68-40e202f47b1c)




