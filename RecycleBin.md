[[images/recyclebin.png]]

This side app serves as a desktop sticky-note to store information that needs quick access.

## Components & Behaviors
- (1000 ms) Update Value: Requires 1-second cycle to determine whether the Recycle Bin is empty or not.

## Mouse Actions
- **Double Left-Clicking the Bag**: Opens the Recycle Bin.
- **Hovering Over the Clipboard**: Displays the current number of files & folders in the Recycle Bin as well as the total size.

## Details
### - :speech_balloon: No Empty Bin Function Here
**NOTICE:** This behavior will become default with the v1.1.0 update.

I believe it is good practice to sit down and go through the contents of your Recycle Bin one by one before deciding to delete files for good instead of just deleting everything in bulk. Otherwise, what was the point of buffering files from getting permanently deleted for days on end?

This is a backup system I find people seldom use to its full potential, and as such I do not have a quick-empty action active in the skin. However, for those who are fully confident with the way they use the Recycle Bin, there is a commented line of code in the `.ini` file under the [Variables] section that you may uncomment so that the following behavior gets activated:
```
; EmptyBin=[!CommandMeasure RecycleBinStats "EmptyBin"]
```
- **Right-Clicking the Bag**: Empties all the contents of the Recycle Bin (after confirmation).