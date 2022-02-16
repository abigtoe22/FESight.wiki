**Note: If you already normally use BizHawk to run FE, skip to step 2.**

1. Follow the instructions to download and run BizHawk from this page: https://tasvideos.org/BizHawk. I'll summarize the steps here:
    - You will need to download and install their [prereqs package](https://github.com/TASEmulators/BizHawk-Prereqs/releases) first. Download the .zip file on that page and run bizhawk_prereqs.exe. Note: It is an unsigned installer, Windows Defender will warn you of an unknown publisher, it is safe to proceed.
    - The installer will install a Visual Studio C++ redistributable package, and prompt your computer to download .NET Framework 3.5 from Windows update. (It is possible your Windows installation already meets these prerequisites, so you can skip to trying to run Bizhawk first and then come back to this step.)
    - Download BizHawk 2.7. Click on the "Windows binary" link [found here](https://tasvideos.org/BizHawk/ReleaseHistory#Bizhawk27).
    - Unzip the .zip file wherever you would like to keep BizHawk on your computer. It's easier to avoid using locations that require administrative privileges like Program Files because BizHawk will want to write temporary files to its own directory. Keep track of the location to which you extracted the .zip file.
    - Run EmuHawk.exe from BizHawk folder just to make sure everything loads fine. Try loading a seed to test.
    - You may wish to do some initial configuration for BizHawk to make running FE more convenient. I've outlined the settings I use in this section: [[Configuring BizHawk to run Free Enterprise Seeds|Configuring BizHawk to run Free Enterprise Seeds]]

3. Download the latest FESight.zip from my repo here: https://github.com/abigtoe22/FESight/releases

4. Inside the FESight.zip file is a folder called "ExternalTools". This is a special folder looked for by BizHawk (but BizHawk doesn't start off with that folder). Extract the ExternalTools folder into the BizHawk directory. You should have a file called FESight.dll and an Icons directory in ExternalTools.

5. Run EmuHawk.exe and open up a Free Enterprise seed. (seed should be at least version 4.5.0b)

6. In the EmuHawk top-level folder go to Tools -> External Tools -> FESight.
    - ![fesight_load](https://user-images.githubusercontent.com/99065165/154312021-1c856ecd-7a48-46e8-b579-549eb13b468d.png)

7. Click "Yes" on the dialog asking you to confirm loading the plugin.
    - ![confirm_loading](https://user-images.githubusercontent.com/99065165/154312486-6bd29750-633f-4a86-b76a-897a75702b8f.png)

8. That's it! You should see a window something like the following with Key Items, Locations, Objectives, and a Timer.
    - ![fe_sight_example](https://user-images.githubusercontent.com/99065165/154312711-b769d662-8e39-48d9-be4a-4849b9534330.png)

