# Basics
We use mini-maps in Cubes to help the player navigate labyrinths.

The basic design for the mini-map is, that we have an additional camera, that observes the labyrinth from the top but only views a special layer and displays it in an additional viewport on screen.

Objects that are supposed to show up in the mini-map therefore have to be on this layer called 'Minimap'. As GameObjects can only be present on exactly one layer, it may be necessary to create copies of objects, that should be visible by the main camera and the mini-map camera. This usually includes at least a copy of the labyrinth itself, so the outlines show up on the map.

# GameSceneUI
## Minimap display
This UI element displays the view of the MinimapCam. This GameObject is part of the GameSceneUI that should be present in every scene. This GameObject is completely transparent while the player is not in dungeon.

# The prefab
We have a prefab named 'MinimapComponents' that contains the very basic elements you will want for a mini-map.

## MinimapFade
One Component of the prefab ist the MinimapFade script, that will turn the Minimap display opaque when getting close to the dungeon.

## MinimapCam
The MinimapCam is a static top-down camera that is focused on the labyrinth. 

## Minimap Cover
These simple, flat shapes are objects, that are only visible to the MinimapCam and cover the minimap. By moving beneath them the player can turn them transparent to reveal the underlying structures.