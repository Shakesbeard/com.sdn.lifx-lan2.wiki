# Homey LIFX (LAN) Driver App
## About
I started this reimplementation of the LAN protocol driver for Homey, because I needed the responsiveness for various integration tasks. For those usecases the cloud api simply was too slow and/or unreliable due to connectivity issue. Of course I do not want to be left in the dark should the internet access go down either.

Get the lastest released stable directly from the App Store: **[LIFX (LAN)](https://homey.app/a/com.sdn.lifx-lan2)**

Zone Memory is out. Instead of implementing this for LIFX only I published this as a separate app. It will memorize the state of ALL your lights, regardless of brand and set of capabilities. You can get it here: [Zone Memory](https://homey.app/de-de/app/com.sdn.zone-memory/Zone-Memory/)

## App Support
If you got a GitHub account you can file an issue [here](https://github.com/Shakesbeard/com.sdn.lifx-lan2/issues). Otherwise you can drop an Email to [Support](mailto:support@strange-domain.net?subject=com.sdn.lifx-lan2%20Support%20Request). For general troubleshooting, questions or instructions for crash reports please see [FAQ & Troubleshooting](https://github.com/Shakesbeard/com.sdn.lifx-lan2/wiki/FAQ-&-Troubleshooting).

## Supported Languages
If you want to help me add a translation for your native language please get in touch or send me a pull request.
* German
* English

## Contributing
I am open to any feedback, suggestions and the likes. Also I am fully aware that the code still has a lot of potential for improvement. However, if you want to contribute to this app please mind the following:
* Feel free to fork, modify and send me pull requests. But this is not my main repository, so rebasing might be required.
* If you have found a problem or have a suggestion, please file an issue.
* You are happy and full of joy? Buy me a beer or write a nice review on the App Store 😄 

## Test Environment
My home is my test environment, which currently sports 16 actively used LIFX devices, consisting of Original 1000, LIFX A19, LIFX Beam and LIFX Tile. If you have a larger number of LIFX devices please [contact me](mailto:support@strange-domain.net?subject=com.sdn.lifx-lan2%20Test%20Environment), I would be interrested in some metrics of bigger installations.

## Usage Examples
_All these examples are possible without using LIFX Scenes, LIFX Cloud or any additional LIFX App._
* **Auto Light:** Multisensors track the room activity and light level. All lights are controlled based on that.
* **Media Center:** Control dim level of active lights based on the playback status.
* **Night Light:** Depending on the info if everyone is asleep the lights are reconfigured to a low dim level and reset when someone is recognized as awake.
* **Artificial Sunrise:** Wake up smoothly and naturally even at darkest times 🌚 

_With Homey, the possibilities are basically endless_ 😄

## Dependencies
For the sake of integrity all depended node modules are checked in to this respository. So you can basically just download the code and install it directly using Homey CLI if you want to be crafty.
_**However, I highly suggest you install the officially released version from the Homey App Store: [LIFX (LAN)](https://homey.app/a/com.sdn.lifx-lan2)**_

This app uses an active fork of the lifx lan client library, which can be found [here](https://github.com/node-lifx/lifx-lan-client).

# Special Thanks
* Remco M (aka caseda)
* Robert Kelb
* petterHomey
* Bas van den Bosch (for sharing the old lan driver, which inspired me to build this)
* Emile Nijssen (aka WeeJeWel)
* Ramón Baas
* Matt Redding (LIFX Hardware Engineer)
* And of course all the nice guys at [LIFX LAN Client](https://github.com/node-lifx/lifx-lan-client/) for the underlying controller library

_This all would not have been possible without you guys!_