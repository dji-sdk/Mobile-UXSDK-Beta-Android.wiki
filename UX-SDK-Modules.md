Starting from Beta 3, UX SDK is now split into multiple modules. With this approach developers can pick and choose only the modules that they need. This page documents the released widgets and panels per module. More modules will be added in future releases, as well as more widgets and panels for each of the existing modules.

## Core Module
 |Package|Description|
|---|---|
| `dji.ux.beta.core` | Basic functionalities required to make a flying application. Contains all the building blocks such as base classes for widgets, panels, UX keys. **All other modules depend on the Core module.** |

<details> 
<summary markdown="span">List of Core Widgets & Panels Released</summary>

  * [[Dashboard|Dashboard-Widget]]
    * [[Compass|Compass-Widget]]
    * [[Altitude|Altitude-Widget]]
    * [[AMSL Altitude|AMSL-Altitude-Widget]]
    * [[Distance Home|Distance-Home-Widget]]
    * [[Distance RC|Distance-RC-Widget]]
    * [[Horizontal Velocity|Horizontal-Velocity-Widget]]
    * [[Vertical Velocity|Vertical-Velocity-Widget]]
    * [[VPS|VPS-Widget]]
  * [[FPV|FPV-Widget]]
    * [[FPV Interaction|FPV-Interaction-Widget]]
  * [[Remaining Flight Time|Remaining-Flight-Time-Widget]]
  * [[System Status List|System-Status-List-Widget]]
    * [[eMMC Status | eMMC-Status-List-Item-Widget]] 
    * [[Flight Mode | Flight-Mode-List-Item-Widget]]
    * [[Max Altitude | Max-Altitude-List-Item-Widget]]
    * [[RC Battery | RC-Battery-List-Item-Widget]]
    * [[RC Stick Mode | RC-Stick-Mode-List-Item-Widget]]
    * [[SD Card Status | SD-Card-Status-List-Item-Widget]]
    * [[Travel Mode | Travel-Mode-List-Item-Widget]]
  * [[Top Bar|Top-Bar-Panel-Widget]]
    * [[AirSense|Airsense-widget]]
    * [[Battery|Battery-Widget]]
    * [[Connection|Connection-Widget]]
    * [[Flight Mode|Flight-Mode-Widget]]
    * [[GPS Signal|GPS-Signal-Widget]]
    * [[Remote Controller Signal|Remote-Controller-Signal-Widget]]
    * [[Simulator Indicator|Simulator-Indicator-Widget]]
    * [[System Status|System-Status-Widget]]
    * [[Video Signal|Video-Signal-Widget]]
    * [[Vision|Vision-Widget]]
  * [[User Account Login|User-Account-Login-Widget]]

</details> 

## Camera Core Module
 |Package|Description|
|---|---|
| `dji.ux.beta.cameracore` | Basic settings and controls for gimbals and cameras. |

<details> 
<summary markdown="span">List of Camera Core Widgets & Panels Released</summary>

  * [[Auto Exposure Lock|Auto-Exposure-Lock-Widget]]
  * [[Camera Controls|Camera-controls-widget]]
      * [[Camera Capture|Camera-capture-widget]]
        * [[Shoot Photo|Shoot-photo-widget]]
        * [[Record Video|Record-video-widget]]
      * [[Camera Settings Menu Indicator|Camera-Settings-Menu-Indicator-Widget]]
      * [[Exposure Mode Settings Indicator|Exposure-Settings-Indicator-Widget]]
      * [[Photo Video Switch|Photo-Video-Switch-Widget]]
  * [[Focus Exposure Switch|Focus-Exposure-Switch-Widget]]
  * [[Focus Mode|Focus-Mode-Widget]]

</details> 

## Visual Cameras Module
 |Package|Description|
|---|---|
| `dji.ux.beta.visualcamera` | Extensions for vision camera widgets. |

<details> 
<summary markdown="span">List of Visual Cameras Widgets & Panels Released</summary>

* [[Camera Config Aperture|Camera-Config-Aperture-Widget]]
* [[Camera Config Exposure Value|Camera-Config-Exposure-Value-Widget]]
* [[Camera Config Shutter|Camera-Config-Shutter-Speed-Widget]]
* [[Camera Config White Balance|Camera-Config-White-Balance-Widget]]
* [[Camera Config ISO-EI|Camera-Config-ISO-and-EI-Widget]]
* [[Camera Config Storage|Camera-Config-Storage-widget]]
* [[Camera Config SSD|Camera-Config-ssd-widget]]

</details> 

## Map Module
 |Package|Description|
|---|---|
| `dji.ux.beta.map` | Contains the Map Widget and isolates all external dependencies such as Google Maps, Here Maps, or Gaode Maps. |

<details> 
<summary markdown="span">List of Map Widgets & Panels Released</summary>

## [[Map|Map-Widget]]

</details> 

## Hardware Accessories Module
 |Package|Description|
|---|---|
| `dji.ux.beta.hardwareaccessory` | Widgets for drone accessories. |

<details> 
<summary markdown="span">List of Hardware Accessories Widgets & Panels Released</summary>

* [[RTK|RTK-Widget]]
  * [[RTK Enabled Widget|RTK-Widget#rtk-enabled-widget]]
  * [[RTK Satellite Status Widget|RTK-Widget#rtk-satellite-status-widget]]

</details> 

## Training Module
 |Package|Description|
|---|---|
| `dji.ux.beta.training` | Widgets for simulation and flying training. |

<details> 
<summary markdown="span">List of Training Widgets & Panels Released</summary>

* [[Simulator Control|Simulator-Control-Widget]]

</details> 