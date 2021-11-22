To add GCI to an existing panel you need to perform the following steps

- Unzip the gci_xx.zip file to your ‘gci repository’ folder (highly recommended).
- You get the following folders and files
  - ‘docs’ with the ‘gci_xx.pdf’ documentation (this document),
  - ‘lib’ with the ‘gci_xx.lua’ library (precompiled lua bytecode),
  - ‘resources’ with 
    - one ‘gci.json’ configuration file (empty configuration structure) and 
    - a few JSON configuration files with sample configurations plus
    - ‘logic.lua’ (sample panel logic code)
- Select your panel for editing
- Open the panel folder in Explorer (you can use the ‘Folder’ option in the Create/Edit tab)
- Copy the two folders ‘lib’ sand ‘resources’ to the open panel folder,
- Close the explorer window.
- Copy the content of the ‘logic.lua’ sample file to the ‘logic.lua’ script of your panel. Put it before any of your own code if present.

#### NOTE
The panel structure (folders, scripts and info) is only accessible from the ‘Create/Edit’ tab. If you created or downloaded your panel in the ‘Home’ tab, you need to create a new panel in the ‘Create/Edit’ tab and add your ‘Home’-Panel using the ‘Add a layout from…’ option. If you never used the ‘Create/Edit’ tab for Panels, please watch [this video related to panel creation and scripting](https://youtu.be/qG00cxgJk8Q) created by an expert user of Air Manager.
