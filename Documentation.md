This app makes it easy to create folders for a Shot, Asset, Sequence (or others) directly from 
Shotgun. The app is effectively a bridge between shotgun and the `tank.system.Schema` API.

When enabled for a project, the app will automatically register a Tank Action called "Create Folders"
for a number of common entities in Shotgun. A user may then select one or more of these items 
(e.g. Shots) and this app will create the folder scaffold on disk for them.

If you have any static folder structure associated with the project level, this will be automatically
created at the same time as the folders for any other entity is created.

For more details how the folder creation process works, see the API documentation for the 
folder creation.

### Configuration

The configuration file for the folder creation can be found in the core folder in the project
configuration. For more information about the syntax of this file and how to work with it,
see the main Tank documentation. 

### Hooks

In order to create structure on disk, a hook is used. 
This means that you can customize things like permissions to suit your studio needs.
The hook is passed two parameters; the path that should be created an an sg_entity parameter
which is either None for a folder which is not connected to any shotgun entity or a Shotgun
data dictionary with information about the entity connected to the folder in the case when a
dynamic Shotgun folder is being processed. 

### Controlling who can create folders

The Tank Action which gets installed in Shotgun when this app gets turned on has no permission
restrictions. However, it may make sense to limit its permissions so that for example only
Managers and Admins can create new folders. If this is desirable, you can adjust it via the 
`Deny Permission Roles` for the Tank Action entity inside of Shotgun:

<center>
![API](images/control_permissions.png) 
</center>

