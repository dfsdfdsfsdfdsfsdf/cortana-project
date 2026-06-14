# Project Cortana

Feel free to fork this, add to it or change it to any way you like.
-----
### Overview

This project aims to create a full Halo Cortana like assistant for the user, integrated into Smart Glasses and on a desktop pc with the same chat logs transfered over, the end goal is to have the assistant act like an agent in a sense as you go across your day.
-----
# Hardware
 - ESP-32 S3
 - Laptop
 - Small OLED display
 -  3 buttons
 - More to be added as I add functions
 - Local Ollama server and MariaDB accessible via Tailscale (or just port forward but I'm planning on using Tailscale)
 -----
# Core Functionality

#### ESP-32
##### Current
- Saves chat in live session
- Can communicate via console and responses show up on screen
#### Future
- Command activated communication then STT (think along the lines of 'HEY Alexa') 
- TTS Responses
- Integration into smart-glasses
- Connection with fitness trackers to access live heart rate and other health stats to appear on the glasses HUD
- Live mini map with location 
- ability to do regular commands example 'cortana give me directions to the closest store' then a route pops up on your in glasses map
- Live updates on calendar with reminders

  -----
## PC
#### Current
- not built yet
#### Future
- STT and TTS communication
- voice activation
- ability to do commands like 'Hey Cortana start work environment' then the assistant would close all tabs and open ones you predetermined Necessary for your work
----
# Platforms

- PC
- ESP-32 S3
