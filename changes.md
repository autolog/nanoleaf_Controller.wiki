### Version 1.1.0

* **New**

  - Added support for White Colour limits (1200K to 6500K) in Indigo UI (Indigo 7.1 feature)

* **Bug Fixes**

  - Ignore disabled devices when polling.
  - Minor tidying up of code

* **Documentation**

  - Updated documentation and moved to Wiki. Change information now in Wiki

### Version 1.0.6

* **New**

  - Added physical device MAC Address to device state and device config dialogue.
  - Added capability to update device IP address in case it changes e.g. it might be reset via DHCP.
  - Added auto-discovery if polling detects a device is no-ack.
  - Added error warning message if a device IP Address change is detected.
  - Enhanced discovery messages to include MAC Address and host address (in case overridden).

* **Bug Fixes**

  - Corrected message typos.
  - Corrected bugs in polling logic.
  - Corrected bug in nanoleaf device deletion logic.

* **Documentation**

  - Updated the README documentation to reflect the latest changes.

### Version 1.0.5

* **New**

  - Added additional error checking in discovery process.
  - Added capability to specify host computer address.
  - Added Refresh effects list button to Set Effects Action configuration.

* **Bug Fixes**

  - Title cased Nanoleaf name.

  - A user has reported problems with this release - so I have marked it as a pre-release until the issues are resolved

### Version 1.0.4

* **New**

  - Discovery now runs on a separate thread so that existing Indigo nanoleaf devices are immediately active on plugin start and reload.

* **Bug Fixes**

  - Processing work-around added to enable Indigo action ‘Set RGBW Levels’ to work.

### Version 1.0.3

* **Bug Fixes**

  - Removed testing logic which was preventing the nanoleafs connecting to the plugin.

### Version 1.0.2

* **INFO**

  - For info only - this version now superseded.

* **Bug Fixes**

  - Added better error handling in the base library.
  - Removed timer processing that isn't required.
  - Minor bug fixes.

### Version 1.0.1 (for info only - now superseded)

* **INFO**

  - For info only - this version now superseded.

* **Bug Fixes**

  - Fixed error in polling processing + minor bug fix.

### Version 1.0.0

* **INFO**

  - For info only - this initail version now superseded.