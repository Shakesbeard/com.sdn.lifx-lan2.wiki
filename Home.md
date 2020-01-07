# Homey LIFX (LAN) Driver App
## About
I started this reimplementation of the LAN protocol driver for Homey, because I needed the responsiveness for various integration tasks. For those usecases the cloud api simply was too slow and/or unreliable due to connectivity issue. Of course I do not want to be left in the dark should the internet access go down.

Get the lastest released stable directly from the App Store: **[LIFX (LAN)](https://homey.app/a/com.sdn.lifx-lan2)**

## Test Environment
My home is my test environment, which currently sports 16 actively used LIFX devices, consisting of Original 1000, LIFX A19, LIFX Beam and LIFX Tile. If you have a larger number of LIFX devices please [contact me](mailto:support@strange-domain.net?subject=com.sdn.lifx-lan2%20Test%20Environment), I would be interrested in some metrics of bigger installations.

## Usage Examples
_All these examples are possible without using LIFX Scenes, LIFX Cloud or any additional LIFX App._
* **Auto Light:** Multisensors track the room activity and light level. All lights are controlled based on that.
* **Media Center:** Control dim level of active lights based on the playback status.
* **Night Light:** Depending on the info if everyone is asleep the lights are reconfigured to a low dim level and reset when someone is recognized as awake.
* **Artificial Sunrise:** Wake up smoothly and naturally even at darkest times :D

_With Homey, the possibilities are basically endless :D_

## Dependencies
For the sake of integrity all depended node modules are checked in to this respository. So you can basically just download the code and install it directly using Homey CLI if you want to be crafty.
_**However, I highly suggest you install the officially released version from the Homey App Store: [LIFX (LAN)](https://homey.app/a/com.sdn.lifx-lan2)**_

This app uses an active fork of the lifx lan client library, which can be found [here](https://github.com/node-lifx/lifx-lan-client).