[[images/timeoutsettings.png]]

This UI skin helps modifying the timeout value of the suite, after which the skin will automatically deactive itself to reduce resource consumption. It is accessed through the context menu of the [[ToggleSwitch]] skin.

### Applying Changes
This UI saves and applies all changes as they are being made. No refresh is required.

# Fields
### Timeout Value
This value determines the number of seconds of inactivity before the suite is deactivated. The default value is `600` seconds (10 minutes).

Setting the value to `0` or less will deactivate the timeout feature.