# ESPHome Control for Novoferm Novoroll Garage Door Controller

## Overview

This is the YAML code to control a Novoroll garage door opener using an ESP32 microcontroller via ESPHome.

The Novoroll controllers have a 'trigger' input, which is typically connected to a remote switch, such as a keyswitch, to operate the door without the radio fob. I wanted to use this to control to door via a microcontroller using ESPHome.  I wanted an ESP32 with BLE so I could detect my bike's GPS tracker's BLE beacon and automatically close the door when I leave, or open it again when I return.

## Hardware Setup

### Power

First thing you'll need is to power the ESP32.  There are power connections on the inside of the Novoroll, but these were 12V and I didn't want to rely on them, so I just used an external USB charger to power the ESP32.  

### Door Trigger

The separate power supplies means that I can't guarantee the ground levels are the same everywhere.  To make sure I could trigger the door safely, I added an LTV-817A-A optoisolator; this simply connects on the LED side to the chosen GPIO pin and GND.  On the Novoferm side, it connects to the "F" connectors (these controllers are *not* well-documented).  I can't remember if this is powered or pulls low, but it works either way.

### Sensors

There aren't any outputs from the controller, so I had to add my own, using some glass reed switches; the sort of thing you'd find in home intruder systems.  These give me endstop sensors so the ESP32 knows where the door is.  You can just pick a GPIO pin and wire them straight in, ground one side and the GPIO pin the other. The code uses the internal pullup resistor, resulting in an inverted sensor (which is what you want, as it fails 'safe').

## BLE

My bike tracker has a BLE beacon, so I needed to go into its app and note the MAC address.

## Software Setup

Run through the [ESPHome](https://esphome.io) [getting started](https://esphome.io/install/getting-started/) instructions.  When you're ready, pop the YAML in this repository into the code window in the ESPHome editor.  You'll need to set parameters:

| Line | Parameter | Description |
|------|-----------|-------------|
| 5 | name | Give it a better name if you like |
| 6 | friendly_name | Give it a better friendly name, too |
| 9 | variant | Make sure you're compiling for the right board |
| 15 | key | set a strong API encryption key - you'll need this for Home Assisstant | 
| 21 | ssid | your WiFi SSID |
| 22 | password | your WiFi Password |
| 25 | password | your fallback wifi hotspot password |
| 27 | use_address | remove this if you're using mDNS properly ;) |
| 65 | number | set the GPIO pin for the top endstop |
| 82 | number | set the GPIO pin for the bottom endstop |
| 98 | mac_address | set the MAC address from your BLE beacon | 
! 129 | lambda | change the away timeout if you want a different length of time | 

It should be a simple process to compile and flash the code to the ESPHome.

## HomeAssistant Setup

Install the ESPHome integration, if you haven't already and add the new controller as a device. You'll need the IP address and the API key from line 15.

You should then see entities in the device that look something like this:

<img width="208" height="217" alt="image" src="https://github.com/user-attachments/assets/4514613b-52fc-4548-9a8f-05f3dfe2b820" />

(My bike tracker has a different name to the published code ;) )

And that's about it - add these to a dashboard if you like

## Operation

- Door Lock will prevent the door from opening and closing when you operate the cover controls. It won't stop a manual (e.g. keyfob) open/close command.  Closing the door on leaving *always* fires, regardless of whether the door control is 'locked'
- The sensors are useful to see but aren't really necessary. All you really need is the cover control.  The stop action doesn't do anything (but you can make it do something if you like) and you kinda have to wait for the door to complete an action before doing the next one, so it isn't as responsive as the radio key fob but that's OK for my basic use.
- I added a Daily Schedule and an automation to turn the 'lock' on and off automatically, so it's 'locked' at times I won't likely be going out (or coming home).  This avoids false activations - you can always override the schedule by manually engaging or disengaging the 'lock' first.
