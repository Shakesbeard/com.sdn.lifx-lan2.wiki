# LIFX Features
The app does not make a difference between device types during pairing. What a light device is capable of or not is detected after pairing. Flow cards for individual devices are shown only if the device supports that particular feature.
# LIFX Scenes
Scenes are a LIFX Cloud feature. Those flow cards can be used only after configuring your cloud access token in the App Settings.
# Device UI
## Primary UI
* On/Off Quick Action
* Dim Level and Infrared Level (if supported by the device)
* Color Selection (if supported by the device)
## Device Settings
_The device settings are just showing details about the device. There is nothing to configure there._

Power consumption values are provided by the app automatically. If you have a light which is missing those values please raise an issue and include the Product Name and Version shown in the _Devices Overview_ of the _App Settings_ menu.

**Example:** LIFX Tile 1-55-768

_Note: If you set the energy settings manually the app will not update them automatically._
## App Settings
* Polling Interval: For light status requests. _**Only change this if really necessary.**_
* Developer Token: This is required for LIFX Cloud Access.
* Default light transition duration: Defines the default transition time if no duration is given in by flow cards. This also is the transition time when using the Homey App's device UI.
* List of all devices: Lists all paired devices including networking details.
# Flow Cards
## Trigger Cards
### All Lights
* Turned On
* Turned Off
* Dim Level Changed
* Light went offline
* Light came online
* Ambient Light Level Changed
### Generic
_These cards provide the device name (as labeled in Homey) as tag for the flow's context._ 
* A light went offline
* A light came back online
## Condition Cards
### All Lights
* Is On|Off
## Action Cards
_All action cards support optional custom duration for setting the transition time where technically possible._
### All Lights
* Turn On
* Turn Off
* Toggle On/Off
* Set Dim Level
* Set Relative Dim Level
* Set Light Temperature
### Lights with Color Support
* Set Saturation
* Set Color (by hue)
* Set Color (color selector)
* Set Color (by rgb hex)
* Set Random Color
* Play Effect: Glow
* Play Effect: Saw
* Play Effect: Pulse
### Lights with Infrared Support
* Set Infrared Level
### Multizone Device Specific
_Currently there are two kinds of multizone devices available: LIFX Beam, LIFX Z_
* Simple Set Multizone (6 Zones)
* Set Multizone: See [here](https://github.com/Shakesbeard/com.sdn.lifx-lan2/wiki/Action-Card:-Set-Multizone) for details on how this action works.
* Play Multizone Effect: Move
* Stop Multizone Any Effect
### Chain Device Specific
_Currently there are two kinds of chain devies available: LIFX Tile, LIFX Candle_

_Note: Effects for this device type currently require LIFX Cloud access._
* Play Effect: Flame
* Play Effect: Morph
* Stop Any Endless Effect
### LIFX Scene Cards
* Activate a Scene
* Set color of lights in a scene
* Set brightness of lights in a scene
* Turn on lights in a scene
* Turn off lights in a scene
### Homey Zone Cards
_The zone cards not just control the selected zone but all subzones as well. So if you selected the zone '2nd Floor' all rooms/zones defined under that zone will be affected as well._
* Turn lights in zone on
* Turn lights in zone off
* Set the color in a zone
* Set a random color in a zone
* Set color in zone using rgb hex code
* Set dim level in zone
* Set relative dim level in zone
* Set light temperature in zone
* Play Effect in Zone: Glow
* Play Effect in Zone: Saw
* Play Effect in Zone: Pulse

# Limitations
* Firmware effects for LIFX Tile & LIFX Candle can only be controlled through cloud access
* LIFX Tiles cannot be controlled individually. Only all tiles of one controller can be controlled together.
* Power consumption for Tile and multizone devices (BEAM, Strip,..) are vague as calculating it by every lit led would cost too much network traffic.
* Ambient light flux is showing for all devices, but I don't know if all devices support that. This feature might be removed if found not useful.
* No fixed listed IPs for lights supported. Discovery broadcast packages must be allowed to find the devices.
