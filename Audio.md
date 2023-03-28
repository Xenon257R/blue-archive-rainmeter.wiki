[[images/audiobutton.png]]

This side app serves as a button to toggle [[AudioVisualizer]] on and off.

## Components & Behaviors
- (1000 ms) Update Value: Requires 1-second cycle to determine whether the Audio Visualizer is on or off.

## Mouse Actions
- **Left-Clicking the Visualizer**: Toggles on/off AudioVisualizer.

## Details
### A Mini-Visualizer of RNG
You can determine whether or not the Audio Visualizer is active depending on whether this skin is "visualizing" as well. It does not measure actual audio levels; it simply generates a random animation frame every second. This can be helpful in determining whether the AudioVisualizer is active but missing/hiding itself or other miscellaneous situations.