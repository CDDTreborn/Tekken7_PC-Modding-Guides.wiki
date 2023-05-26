# 1. **Pre-Requisites**

- Tekken Game
- Wwise Audio
- Wwise Gui Util Exe
- TFM Audio (Optional)
- Tekken-7-Extracting-Packing-Tools-master (Optional)

# 2. **Extracting .wem from Tekken 7**
_(If you have already previously extracted the whole game then simply find your .wems in the TekkenGame/Content/WwiseAudio folder)_

Unzip the Tekken-7-Extracting-Packking-Tools-master

Run the "Generate Config.bat" by double-clicking it. It will find your game files. 

Go to the "Extract" folder and double-click "Extract Sound Assets.bat"

A cmd window will open and start extracting the .wem files. It will also create a "Sound Assets" folder to hold the extracted files inside the "Extract" folder.

In the created "Extracts" folder go to "Sound Assets" folder and then continue until you reach the .wems (Tekken/Game/Content/WwiseAudio)

# 3. **Converting .wems to .wav**

_(This process allows you to turn all of the .wems into .wavs which allows you to listen to them with any audio software. This way you can know exactly which sound you are replacing. If you already know what number the sound is or don't care and want to be random you can skip this step.)_

Unzip the file t7voicemod.zip.

Go to your extracted .wem files (From step 2) and look for a character sound-bank file that you want to use. Example: AkBankVoiceBRY.bnk

Make a copy of the .bnk and paste it into the unzipped t7voicemod folder. Then drag and drop the .bnk onto a file called extractwavs.bat. A cmd window will open. Hit enter and it will extract all of the .wems as .wav files. Grab all of the .wavs and move them to a separate folder.  



# 4. **Setting up Wwwise Audio**

- Grab a copy of the WWise Audio Launcher (https://www.audiokinetic.com/en/download/). You may need to log in/register. Once you have the launcher open, go to Install New Version and grab a 2018 version (I am unsure if any/latest versions work or not but I use this one.)

- Once you have it downloaded launch it and follow the setup instructions on the TekkeMods.com guide 






