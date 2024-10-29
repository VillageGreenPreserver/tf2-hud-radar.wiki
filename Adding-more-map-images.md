If you wish to help out with this project, you can contribute more map images. The priority is to get all the maps in the "Core Game Modes" section of casual matchmaking done first.

## Making the VTF

### Screenshots

After loading into the map, run the command `cl_leveloverview 1`, this will give you an isometric top down view. Increase the number until you can just about see the entire map.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/cl_leveloverview%201.webp" width="400"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/cl_leveloverview%209.webp" width="400"/>

Use the command `setpos 0 0` to set your position to the center of the map. If the map is not centered, adjust the values until it is. Write these values down to make your life easier in the future.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/setpos%200%200.webp" width="400"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/setpos%20-6000%201350.webp" width="400"/>

Turn noclip on and create binds for the commands `+moveup` and `+movedown`, to move vertically up and down. This allows you to get different layers for maps that have verticality. You are unlikely to get the whole layer in one clean screenshot, so you'll have to edit together multiple images.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/layer%200.webp" width="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/layer%201.webp" width="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/layer%202.webp" width="300"/>

Make sure to take the screenshots at high quality graphics settings and to run the commands `cl_drawhud 0`, `glow_outline_effect_enable 0` and `mat_hdr_level 0`. These turn off the hud and the outlines around objectives and lessen the amount of green leakage on maps that have green backgrounds.

### Editing

You need an image editing software that supports layers and preferably a [plugin](https://nemstools.github.io/pages/Miscellaneous-PDN_VTF_Plug-In.html) that allows you to export the layers straight to an animated vtf.

Crop the images to a square or a rectangle with a 2:1 aspect ratio. Select a shape that utilizes the space efficiently to cut down on file size. Make sure that the center of the image doesn't move after cropping, else the image will be misaligned.

Resize the images so the width and height are a power of two, ie. 512, 1024, 2048 etc.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/size%201024%201024.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/size%20512%201024.webp" height="300"/>

The layers are most likely going to have to be a composite of multiple screenshots, I like to start with the bottom layer and go up from there. Combine the lowest point of each part of the map to your first layer. My method is to add a screenshot to a layer below my current one and erase the area I want to add.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/layer%20painting.webp" height="300"/>

I recommend only doing the first layer, then carrying on with the rest of the guide, then coming back to finish all the other layers.

Add a 1 pixel black border around the images, this will make the background black when the radar goes past the edge of the image.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/border%201.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/border%202.webp" height="300"/>

### VTF Settings

Use the DXT1 format to cut down on file size and make the different layers into frames of an animated vtf. Set the `Clamp S` and `Clamp T` flags to stop the image repeating when the radar goes past the edge of the image.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/vtf%20settings.webp" height="300"/>

Give the vtf the same name as the map file and place it in materials/vgui/replay/thumbnails/radar/maps

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/file%20path.webp" height="200"/>

## Making the VMT

Create a copy of one of the existing vmts in materials/overview and give it the same name as the map file. Change the path in $basetexture to the vtf you created.

Set the offset of the image, this will align the center of the image to the spot the screenshots were taken at. These will be the values of setpos that I told you to write down. The values need to be inverted, so if you took your screenshots at `setpos 6000 -200` the values will be `$offsetX -6000` and `$offsetY 200`

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/offset%200.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/offset%201.webp" height="300"/>

Rotate the image with `$rotate`. For consistency rotate the image so that the BLU team is on the left side.

Change the image size with `$scale`. If the image is a rectangle then the values need to be 2:1, eg. `$scale [0.2 0.4]`

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/rotate%200.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/rotate%201.webp" height="300"/>

To make the distances line up, adjust the align values. If you're moving too far you need to increase the value. If you're not moving enough then decrease. You can check this by finding a corner in the map as far away from the center as possible and adjusting the values until the radar and reality correspond. If the image is a rectangle then the values need to be 2:1, eg. `$alignX 6000` `$alignY 3000`

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/align%200.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/align%201.webp" height="300"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/align%202.webp" height="300"/>

To add layers set the value of `$layer1`. You can check the zpos at which the layer should change with `cl_showpos 1`. Set unused layers to 9999 or higher if the map is extremely high. You can have up to 5 layers in total by default, but you can add more in `materials/vgui/replay/thumbnails/radar/radar_base.vmt`

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/layer.webp" height="150"/>
<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/showpos.webp" height="150"/>

Add an entry for the map in `resource/ui/mainmenuoverride_radarpreload.res`, this makes the radar work in casual.

<img src="https://github.com/VillageGreenPreserver/radar-wiki-images/blob/main/preload.webp" height="500"/>