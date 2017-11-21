## Usage

### Start Up

When Indigo is restarted or the pluguin is reloaded, the plugin will run a Discovery of nanoleaf devices on the local network (as previously noted in the section above).

The UI Status of nanoleaf devices will initially be shown as 'No Ack' (No Acknowledgement). Once a status update has been received, the standard *light on* or *light off* symbols will be shown as appropriate.

### Indigo UI Home Window Device Info

The discovered nanoleaf devices reside in whatever folder was used when the device was created within the Indigo Home Window (that lists device). The relevant Device info listed in the Window is as follows:

* **State**

  Shows nanoleaf device state, normally an *on* or *off* icon and dimming state from 0 to 100. Can also be a red dot with 'No Ack' (No Acknowledgement) indicating communication has been lost with the nanoleaf device. 

* **Device Name**

  The name of the specified by you when the device was created.

* **Address**

  The random identifier address of the physical nanoleaf device.

* **Notes**

  User specified.

* **Folder**

  User specified.

* **Model**

  This is the nanoleaf device model retrieved from the physical device by the plugin:

  NL22

* **Protocol**

  nanoleaf :)

* **Firmware**

  Shows the nanoleaf firmware version.

### Built-In Indigo Controls

The plugin is implemented as an Indigo Dimmer Device, so the built-in Indigo controls can be be used to control the nanoleaf(s):

![Built-In Indigo controls](wiki_images/built_in_controls.png "Built-In Indigo controls")

The various built-in controls are described below:

* **Turn Off**

  Will turn off the nanoleaf device

* **Turn ON**

  Will turn on the nanoleaf device

* **Brightness Level**

  The field next to the *Turn On* button contains the overall nanoleaf *brightness level* 

* **RGB**

  The color swatch represents the current colour of the nanoleaf device. Clicking on the color swatch launches the Color Picker. You can choose different color modes e.g. RGB Sliders, HSB Sliders etc. The plugin handles the translation of the nanoleaf color model (HSBK) to and from the Indigo color model (RGBW). Whilst there is for the most part a vey good correlation between the two models, there can at times be slight deviations. Adjusting the sliders will alter the color of the nanoleaf device and put the device into *hs* (hue/saturation) mode.

* **W**

  *W* represents White Level and adjusting this alters the brightness of the nanoleaf device and puts the nanoleaf device into *ct* (color temperature) mode. You can also directly enter the White level required in the adjacent field.

* **Temp**

  This is the *White Temperature (kelvin)* of the nanoleaf device and puts the nanoleaf device into *ct* (color temperature) mode. You can also directly enter the *White Temperature (Kelvin)* required in the adjacent field. This will also be adjusted according to the above table

### Device Actions
The nanoleaf devices can be controlled using the built-in standard Indigo Device Actions > Light/Appliance Controls:

* All Off
* All Lights On
* All Lights Off
* Turn On
* Turn Off
* Toggle On/Off
* Set Brightness
* Brighten by %
* Dim by %
* Match Brightness
* Set RGBW Levels

**Note:** Pending a further required Indigo update (to be available post version 7.0.3) to resolve an issue with how the plugin can understand the user input, it is not possible to set the color via an Action.

### nanoleaf Actions

The Plugin provides two additional actions under *'nanoleaf Actions’*:

* Set Effect

* Discover nanoleaf Devices

#### Discover nanoleaf Devices (Action)

  Running this action will cause the plugin to try and discover nanoleaf devices on the local network. Once new nanoleaf devices are found, You can use the *NEW...* command from the main UI to add a new device.

#### Set Effect (Action)

  Use this action to select  an availbale effect already defined on the physical nanaoleaf device. When you run the action the effect will be run on the nanoleaf device.

### Custom States

The plugin provides the following states:

*To Be Advised*

### Scripting

The nanoleaf plugin's ID is 'com.autologplugin.indigoplugin.nanoleafcontroller'.

*Scripting example to follow*