### Prerequisites
1. Install DJI Assistant V2 for FPV
    - This will install the drivers so Windows knows how to interact with the devices when they are plugged in via USB. After running the installer, you don't need to actually run DJI Assistant unless you need to upgrade your firmware to the supported version.

### Steps
1. Plug in goggles to USB, power on
2. Navigate to https://testing.fpv.wtf
    - Click Root, follow prompts.
     
4. Navigate to https://testing.fpv.wtf
    - Run install wftos, follow prompts.
    - Install packages
        - MSP OSD

5. Plug in air unit/lite to USB, power on
6. Navigate to https://testing.fpv.wtf
    - Run install wftos
    - Install Packages
        - MSP OSD

7. Plug FC into usb, check that OSD is configured in BF:
    - https://github.com/bri3d/msp-osd#flight-controller-setup
    - TLDR: 
        - Configure the following in BF CLI:
            - set osd_displayport_device = MSP
            - set displayport_msp_serial = <ConfiguratorUART - 1>
    - Set up your OSD in betaflight, just like you would do for analog.

8. Confirm that everything is working:
    1. Turn on goggles (without them being plugged in via USB)
    2. Turn on air unit (as always, make sure it has a fan blowing over it while on the bench or it will eventually overheat.)
    3. Once DJI OSD is running, press and hold goggles' Back button for 5 seconds (beyond when the display changes images.)
        - Note: The back button is the middle button on the top-right of the goggles when they are being worn (between the record and joystick buttons)
        - ![IMG_20220815_151751 (Small)](https://user-images.githubusercontent.com/6155908/184704033-641164f6-cc77-4a99-aba1-bc28b99dc7da.jpg)
    4. In a moment, the betaflight OSD should appear.

9. Repeat steps 5-8 for all air units/flight controllers with which you want to use MSP-OSD.


### Troubleshooting 
- The rooting step for the goggles was successful, but I can't do anything after reconnecting
    - There is a known issue (as of late July, 2022) where the root step can appear to be successful but some aspect of it does not let you do things with root privileges. You can try running the margarine exploit instead, after which you should be unblocked from doing root-y things.
    - This has another prerequisite of node.js:
        - https://nodejs.org/
    - Steps to run the exploit are here:
        - https://github.com/fpv-wtf/margerine#tldr