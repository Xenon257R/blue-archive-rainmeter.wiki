[[images/globalscalar.png]]

This UI skin helps modifying the `#GScale#` value used by every skin that scales them to your liking. It is accessed through a context menu option of the [[Options]] skin.

### Applying Changes
This UI saves and applies all changes as they are being made. No refresh is required.

# Fields
### Global Scalar
This field accepts a positive numeric value between `[0.5 - 2.0]` inclusive to scale the suite.

:speech_balloon: It is highly advised to not get too experimental with your values, as if you go to small or too large immediately, the skins can get scrunched up/bloated to the point of no return, or worse, straight up crash. If you reached this point, you can manually open the file `@Resources\user\config.inc` and revert the `#GScale#` value manually. `1` is recommended for a soft reset.

### Auto Scale
Pressing the `A` button will tell the skin to automatically calculate a scalar according to your active Monitor's height. An active automation can be identified by the `A` button graphically attaching itself to the numeric value.