# Introduction
This series of articles will give you the information necessary to make basic mods for Prey (2017) using Chairloader Mod Loader.

If you have any questions, feel free to ask them over at the [Prey Discord Server](https://discord.gg/gTz5zpK) in `#prey-modding`.

# Modding basics
Prey is built using the CRYENGINE game engine. The "hard" game logic is written in C++ and is compiled into the *PreyDll.dll* binary file. But the most of the actual game settings are stored in various XML files in the game assets.

## Assets
Game assets are stored in `*.pak` files in the game folder. When running the game, all files from PAKs are combined into a single virtual file system. If a file with the same name exists in multiple PAKs, then PAKs loaded at a later point override files from earlier PAKs.

The game supports two types of PAK files.
1. Regular ZIP archives. You can read and write them using any archive tool (e.g. 7-Zip).
   - GOG and EGS versions use this format.
2. Encrypted PAKs. They can only be read by the game or special extraction tools.
   - Steam uses this format.

## Asset Patching
The game loads PAKs from `GameSDK\Precache` last. This lets you install custom PAKs in this folder with the name like `patch_[any name you want].zip` (e.g. `patch_chairloader.pak`). This is how most existing mods are installed into Prey.

> **Note:** `GameSDK\Precache` folder doesn't exist in EGS version but it's still supported if you make it manually.

## Asset Merging
As part of the modding process, you will need to edit XML files of huge sizes (sometimes thousands of lines long). If do this directly, not only will you go insane, but your mod will be incompatible with every other mod that modifies the same file.

Chairloader solves this problem. As a mod author, you only need to specify the changes to the game files. Chairloader will take all changes from all installed mods and will merge them into a single file.

# Making your first mod
## Prerequisites
### Required
To follow this guide, you must install Chairloader and make sure it works.
1. Install Chairloader
2. Open folder: `ChairManager/PreyFiles`. You should see `FilesExtracted.dat` and a set of folders.  
   ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/78825a4e-36c0-457a-91bf-af4b1b4128cb)

### Optional
Additionally, you can install a few tools to make modding easier.
1. [Visual Studio Code](https://code.visualstudio.com/)
2. [XML Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml)
3. [indent-rainbow for VS Code](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)

## Option A. Using Preditor
> **This is the recommended option.**

Preditor is a mod editor for Prey. Each Preditor project runs in a separate environment. It lets you test mods independent from each other and without risk of damaging your save files.

> **Note:** At the moment, Preditor doesn't support level file merging. Use Chairloader for level mods for the time being.

1. [Enable Developer Mode in Windows](https://stackoverflow.com/a/58048888). This is required because Preditor uses symbolic links to reduce disk space usage when merging non-XML files.
   - If you can't enable Developer Mode or don't use Windows 10, you *MUST* run Preditor.exe as Administrator.
2. Open ChairManager folder.
3. Launch `Preditor.exe`. You should see the Project Select dialog.  
   ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/1a06912f-4a7b-4b4e-a887-c1b4d9aff8cc)
4. Press `New Project`.
5. Fill in the fields.
   - Mod Name. This is the internal name of the mod. It should look like `authorName.mySuperMod`.
   - Display Name. This is the name that the use will see. Example: `My Super Mod`
   - Author. This is your name. Example: `Myself`
   - Has a DLL. If you're making a DLL mod, tick this checkbox and type the DLL name.
   - Project Location. Where to place your mod.
   - Create Project Folder. If ticked, a new folder with the mod name will be created.
   
   ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/67813815-9b2a-4e90-a09e-0bbcd6ff22fa)
6. Press `Create`
7. Select your mod in the project list. This will open Preditor with just your mod loaded.
8. Adjust windows for your liking.  
   <details>
   <summary>Recommended layout</summary>
   
   ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/c46b5e9b-3372-4564-b1e7-c23364ef4c71)
   </details>
   
## Option B. Manually
1. Choose an internal name for your mod. It should look like `authorName.mySuperMod`.
2. Open Prey installation folder and then open `Mods` folder.
3. Create a folder with your mod's internal name (e.g. `authorName.mySuperMod`) in `Mods`.
4. Copy `Examples/AuthorName.ModExample/ModInfo.xml` from ChairManager to the created folder.
5. Open `ModInfo.xml` in a text editor (e.g. VS Code).
6. Adjust attributes to match your mod. See the descriptions above (in Option A. Using Preditor).
7. Open ChairManager
8. Install and Enable your mod.
9. Press `Save mod list` and `Merge mods`.

## Making a simple mod
Now that you have a mod, you can start modifying files. As an example, let's make medkits restore less HP. This guide implies that you use VS Code and shows you a way to search for things in game files.
1. Open `ChairManager/PreyFiles` in VS Code.
2. Press `Ctrl+Shift+F` to open Search All Files.
3. Type `medkit`. This will show a large number of results.
4. Press "View as Tree" and "Collapse All" buttons at the top to make it easier to navigate.
5. Entities (e.g. interactive objects) are defined in `Libs/EntityArchetypes`. Open the first search result in `Libs/EntityArchetypes/ArkPickups.xml`.
   ```xml
    <EntityPrototype
        Name="Medical.MedKit"
        Id="{58D44466-33E6-491B-B0F1-9FE4B0FAE192}"
        Library="ArkPickups"
        Class="ArkMedKit"
        Description=""
        ArchetypeId="10739735956144611826">
        <Properties
            metaTags_ArkMetaTags="3149325216955299302"
            bAvailableForRandom="1"
       ...
   ```
6. The game uses *signals* to apply effects like damage or healing. Navigate to `AppliedOnConsume` element.
   ```xml
            <AppliedOnConsume
                es_RestoredPoints="HEALTH"
                signalpackage_SignalPackage="7745561655334079461">
                <OptionalAbilityRequirement
                    ability_AbilityRequirement="3149325216929346739"
                    signalpackage_AbilityRequirementSignalPackage="10641886185836882035" />
            </AppliedOnConsume>
   ```
7. This element states that when a medkit is comsumed, *signal package* with ID `7745561655334079461` is sent to the player.  
   Signal package is a combination of signals and their values sent at once.
8. Press `Ctrl+Shift+F` and search for `7745561655334079461`.
9. Open the result in `Ark/SignalSystem/Packages.xml`.
   ```xml
    <package
        name="MedKit"
        id="7745561655334079461">
        <signal
            signalID="7745561656291547932"
            value="300" />
   ```
10. It states that this package will create a signal with ID `7745561656291547932` and value `300` (30 health points).
   - You can search all files for `7745561656291547932`. Open the result in `Ark/SignalSystem/Signals.xml` to find out what that signal actually is.
12. You will need to change the value `300` to a different one.
11. Open your mod folder in VS Code. Create a folder named `Data`.  
    ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/5e37fb8a-c6a8-43f6-aa58-d8b8d81ef91a)
12. Create the folders `Ark/SignalSystem` and create an empty file named `Packages.xml`  
    ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/1c1927bc-c5fa-4b6c-8817-fe25983aec49)
13. Copy and paste the root objects from the original file. Don't forget to close the `<packages>` tag.  
    ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/6b85d750-96e9-4cf6-b2ad-02464ab52436)
14. Copy and paste the element for package with ID `7745561655334079461`  
    ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/7cb8d1fb-38b6-47af-abe2-4ac949814765)
15. Change the value to something else. In this case, `10` (1 hp).  
    ![image](https://github.com/thelivingdiamond/Chairloader/assets/20199236/f7c5e70d-b8e0-4f99-93c0-ff89978bc67a)
16. Save the file by pressing `Ctrl+S`
17. Apply the changes in the game:
    - Preditor: Restart Predtior. It will merge the files automatically.
    - Game: Press "Merge Mods" in ChairManager
18. Try it out.
    1. In Debug Menu at the top, press `Campaign -> Clean Load Level -> Lobby`
    2. Jump down to take damage
    3. Spawn a medkit: `Debug Menu -> Items ->Give Item: -> MedKit`