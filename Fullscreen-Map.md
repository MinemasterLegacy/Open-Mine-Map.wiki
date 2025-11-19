# Summary
The Fullscreen map is the bread and butter of the mod. It gives a similar experience to web maps (I hope) while also interfacing with the BTE projection and your player character. 

Map tiles are provied through [OpenStreetMap](https://www.openstreetmap.org), a free and community maintained mapping service that allows people to use its data for various other projects, such as this one.

***
# Navigation

## • Zooming

## • Panning

***
# Buttons

<img width="454" height="105" alt="image" src="https://github.com/user-attachments/assets/0e783141-522b-422c-b8e1-2d7fb7e9ea7a" />

<sub>The 6 primary buttons</sub>

## • Zoom in/out

## • Reset Map

## • Follow Player

## • Configuration

## • Exit

## • Toggle Hud Elements

***
# Text Fields

<img width="1027" height="74" alt="image" src="https://github.com/user-attachments/assets/cdabd07a-1fe6-4c60-9967-8178070bc4ef" />

<sub>The text fields of the Fullscreen Map</sub>

## • Player & Mouse Coordinates
Displays the coordinates of the player and the mouse. If a position is invalid, it will be replaced with "-.-°, -.-°". Coordinates are truncated to 5 decimal places. These are located in the bottom left of the screen

## • Bug Report
This is a clickable field that will take you to the [Issues](https://github.com/MinemasterLegacy/Open-Mine-Map/issues) section of this repository.

## • Contribution
This is a clickable field that links to [OpenStreetMap's Copyright Page](https://openstreetmap.org/copyright) and to any other attribution sources defined in [tileSources.json](File-Structure#-tilesourceskml).

***
# Right Click Menu

<img width="345" height="196" alt="image" src="https://github.com/user-attachments/assets/f6fb1816-5028-4823-8b18-60e10547eac4" />

<sub>The Right Click Menu</sub>

## • Teleport Here
Uses /tpll or /tp to teleport you to the selected location. The command used is determined by the [RCM Uses](Configuration#-rcm-uses) option.

## • Copy Coordinates
Copy the coordinates of the selected location. The coordinates are copied in the decimal-degrees format and truncated to 7 digits.

## • Open In
Can be used to open the selected location in one of the follow applications:
 - Google Maps
 - Google Earth
 - Google Earth Pro\*
 - OpenStreetMap
 - Bing Maps
 - Apple Maps

<sub>\*This option doesn't open Google Earth Pro directly, it instead prompts your system to open a .kml file. The default application for this is usually Google Earth Pro, but if it isn't, an alternate application will be opened.</sub>
