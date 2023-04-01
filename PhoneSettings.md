[[images/phonesettings.png]]

This UI skin helps modifying the specialized parameters of the [[Phone]] skin.

### Applying Changes
This UI saves and applies all changes as they are being made. No refresh is required.

# Fields
### Image
This field accepts a string that identifies the filepath to the image asset you wish to use. The root filepath of the navigation is `@Resources\assets\socialapps\`. The filepath from this root must be written in full, including the file extension. The default value is `momotalk.png`, the fictional social app in *Blue Archive*.

### Display Name
This field identifies the display name this skin will use. The default value is `Momotalk`, the fictional social app in *Blue Archive*.

### Process
This field identifies the process this skin will monitor to determine whether the app is active or not.

:speech_balloon: The best way to determine an associated process is to open `Task Manager` **before** opening the app. After opening the app, identify what processes pop up in `Task Manager`; a single app can have multiple processes, so identify the most unique one that other apps will not share a name with, and put that in this field.

### Execution
This field accepts one or a series of *Rainmeter* bangs that will be executed when the app is clicked.

:speech_balloon: It is suggested to have only your Social App launch via left-click and nothing else.