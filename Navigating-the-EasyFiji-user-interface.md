# Overview of the user interface
When you open EasyFiji plugin, the following window appears.
<p align="center">
    <img src="https://github.com/chenli-git/FijiGui/blob/main/media/displayTab.png" width="300">
</p>

Technical details can be found in [paper].

## This is the EasyFiji Display panel, which include:
### Channel Color section
* Color swatch buttons: Applies the selected color lookup table (LUT). 
* Black swatch button: Turns off display of active channel. 
* AllChs button: Displays all channels together.
* EachCh button: Displays each channel sequentially.  (Scroll the channel slider in the image window).
### Channel Contrast section
* Slider: Adjust the brightest and lowest pixel value in the image.
* Reset: Sets the maximum/minumum possible image pixel intensity
* AutoCh: Automatically adjusts the gain and offset for the active channel.
* AutoAll: Automatically adjusts the gain and offset for all channels.
* Propagate: Apply the gain/offset settings from one image to all other open images that contain the same number of channels.
### Channel Views section
* FFColoc: Colocalization display that specifically highlights colocalized region.
* FFMerge: Merging two fluorescence channels to have better visual effect.
* FGMerge: Merging fluorescence and grayscle channel to have a better visual effect.
* Montage: Splits the channels into individual images, tiles them across the screen, and synchronizes their visualization.* SyncWins: Synchronizes the visualization of multiple images of the same type.
### Stack Views section
* MIP: Maximum intensity projection
* SIP: Sum intensity projection
* Ortho: Orthogonal slices view
* Kymo: Kymograph, [see this](https://imagej.net/plugins/kymograph-builder)
### Miscellaneous Options
* |--um--|: Displays a scale bar and allows the user to manually set a scale.
* Dup: Duplicates the active image window.
* ToClip: Copies the current image display to the system clipboard.


