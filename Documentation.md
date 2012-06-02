Tank has a built in system that handles the creation of standardized directory structures based on a configuration. This makes it easy to quickly produce consistent file system layouts for multiple shots.

This App hooks up the file system creation API methods in the Tank Platform with Shotgun. This makes folder creation an easy task; just select a collection of Shots or assets and click the Create Folders action. 

# How it works
The Launch Folder App allows you to jump from Shotgun into the File System. You can register it for Shotgun entity types such as Shots, Assets and Sequences. Once activated, it will appear on the Action menu:

<center>
![Shotgun](images/create_folders_1.png) 
</center>
<center>
![Shotgun](images/create_folders_2.png) 
</center>


You can select a single or multiple entries in Shotgun and when you click the menu action a standard file browser will be launched (Explorer on Windows, Finder on Mac etc.)

# Configuration

The following parameters can be specified in the configuration for this app:

* **entity_types** is the list of Shotgun entity types where this tank action should be visible on the Actions
  menu. This is an optional parameter and will default to `entity_types: [Sequence,Shot,Asset]`. 

* **deny_permissions** is an optional parameter which lets you limit the visibility of this app. If you for
  example put in `[Artist]` as the value for this parameter, any user belonging to the shotgun permissions 
  group Artist will not be able to see or execute the App. Example: `deny_permissions: [Artist]`.
    
* **deny_platforms** is an optional parameter which lets you turn off this app on certain platforms. If you don't want it to appear on the Tank action menu for a platform, just include it in the the deny_platforms list. Valid values are `Windows`, `Mac` and `Linux`. Example: `deny_platforms: [Linux]`