The Set Multizone action card is enabled to set every single zone. To get this job done we need to use a _Zone Code_.
# The Zone Code
The Zone Code consists of a light description, containing the color, saturation, brightness and kelvin, or a RGB hex code.


You can address as many zones as you like by adding more such data sets separated by ';'.
## Syntax
**Variant A:** hue[0-360],saturation[0-100],brightness[0-100],kelvin[2500-9000];...

**Variant B:** #ff0000;#00ff00;...

_Note:_
* Both syntax variants can be mixed.
* Do not add a trailing ';' to the end of the code.

## Examples
Of course these examples could be better but this is just to demonstrate how it works afterall 😉 
* 0, 50, 50, 2500;50, 50, 50, 2500;150, 50, 50, 2500;200, 50, 50, 2500;250, 50, 50, 2500
* #fff;#ff0;#f00;#f0f;#00f;#0ff
* 0, 50, 50, 2500;50, 50, 50, 2500;#f423a0;#0a34d2

# Zone Start Index
This is a zero based index, which defines where to start setting the LEDs based on the Zone Code.
For example, you can split up your zone settings into multiple cards and set the zones in groups of 10 LEDs.
Setting a zone which does not exist will have no effect. By definition there cannot be more than 256 zones.

# Apply Settings
If you split up your zone settings into multiple cards it might make sense to only apply the settings after sending your last zone configuration to the device. This way all zones will update simultaniously.

# Not Working?
Then you have a syntax error in your configuration string. Check and try again.
