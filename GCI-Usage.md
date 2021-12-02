There a two different use cases, when applying GCI to panels. One use case is for creating new panels from scratch and the second use case is for users that whish to add GCI to their existings panels.

## Create a New Panel with GCI Lite

To create a new panel with GCI support follow the steps
1. Download the SIFF file `Empty_Panel_with_GCI_Lite.siff` from the latest release assets.
2. Start Air Manager and select the `Create/Edit` tab.
3. Switch to the `Panel` list in the left pane.
4. Import the SIFF file into Air Manager. This creates a new panel `Empty Panel with GCI Lite` in the `Panels` list.
5. Mark this panel and select `Clone` from the `General` actions or from the context menu.
6. Edit the information in the `Panel information` dialog.

You have now a new panel with it's own unique UUID. You can start to add instruments to that panel. 

When ready switch to the `Home` tab and select `Air Manager` in the left pane. Select `Panel` from the `Actions` or `Add Panel` from the contect menu. Search for the panel you just created, mark it and select the `Add` button on the bottom. Mark the panel layout and and select the `Add` button on the bottom.

This will insert a reference/link to the new panel into your panel list. Changes to your panel in the `Create/Edit` tab will be immediately active in the `Home` panel.


## Add GCI to an Existing Panel

To add GCI to an existing panel you need to perform the following steps

1. Download the TAR file `gci-1.x.x-lite.tar` from the latest release assets.
2. Unzip the file (7-zip) to a permamnent location (your 'repository')

You get
- a ‘logic.lua’ file
- a ‘lib’ folder with 
  - the ‘gci.lua’ library code
- a ‘resources’ folder with 
    - a sample ‘gci.json’ configuration file 

3. Start Air Manager and select the `Create/Edit` tab.
4. Switch to the `Panel` list in the left pane.
5. Mark the panel you would like to add GCI
6. Select `Folder` from the `Edit` actions. This opens the panel folder.
7. Copy the `lib` and the `resources` folder from your 'repository' to the open panel folder.
8. Close the panel folder.
9. Copy the content of the `logic.lua` file to the `logic.lua` script in the edit pane. Place it before any of your own code if present.

### NOTE

The panel structure (folders, scripts and info) is only accessible from the ‘Create/Edit’ tab. If you created or downloaded your panel in the ‘Home’ tab, you need to create a new panel in the `Create/Edit` tab and add your 'Home'-Panel using the `Add a layout from…` option from the context menu. If you never used the `Create/Edit` tab for Panels, please watch [this video related to panel creation and scripting](https://youtu.be/qG00cxgJk8Q) created by an expert user of Air Manager.
