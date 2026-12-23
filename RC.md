# App name
RC

# Purpose
Universal remote controller for everything but focusing more on tv and some extra features which make sense in this kind of app

# Architecture
Using android as the sender and other end as receiver mainly but not necessary

Android App
- Bridge
  - usb type c
  - wifi and hotspot
  - wifi aware
  - wifi direct
  - bluetooth
  - internet

- Input type
  - Mouse and Keyboard
  - Trackpad
  - Remote controller
  - Game pad and controller , Joystick
  - Drone controller

- Output type
  - Phone and Tablets [Android , Linux]
  - Computer [Linux , Android , Windows , Mac]
  - Tv [Android/Google tv]
  - Browser on above platforms [Firefox , Chrome]
  - Drones

- Extra
  - Fcast [Send and Receive everything that is supported both sides in android app]
  - Torrent [BitTorrent]
  - I2p Torrent [from i2pd and i2p java]
  - mpv [You DO NOT need to follow SPECIFICATION while implementing mpv, except mpv EVERYTHING has to follow SPECIFICATION]

# Instruction
How the app is suppose to function -> You need to support everything to everything using every bridge , you can leave those that are not supportable by the SPECIFICATION but try to support everything

Solve these problems in the app
1. make controllers not scroll able , if i have a remote controller it has to be on fixed page i should not need to scroll to get more options and do not remove any option or feature instead optimize the mapping
2. other then portrait make another option in full screen landscape mode for every input device where the background is black and we can unlock , put the elements where we want and lock again also when we re open the app the mapping should not reset also we can swipe and change the input type while staying in this mode also the edit bar should hide automatically and we need to swipe to get that bar again to protect from misclick and not getting in the way of using the mapping
3. dont put extra text in mapping area and save space as much as possible and use that space for mapping
4. try to reduce overall space taken by ui elements as much as possible and use that for mapping
5. put guide in the app for how to use input devices , how to connect to output devices and from which bridges they can connect to and how to connect to each output device using each bridge , explain it like you are explaining a average joe and not a tech nerd 
6. in settings at the last put which SPECIFICATION was used and which input , output and bridges use that SPECIFICATION
7. Follow all of the points in https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.txt , if you cant access it then ask the data but do not continue without reading it , this is very important
8. support both normal torrent aka BitTorrent and i2p torrent , keep both of them separated in the app and for i2p use i2p SPECIFICATION dont route BitTorrent traffic through i2p and call it i2p torrent
9. Do not put i2p router in the app , the app will connect to router like i2pd
10. Focus on security the most , and have a option in the settings to disable normal internet and BitTorrent completely so if a user want to only use i2p they dont by mistake use BitTorrent
11. look at i2pd and i2p java and based on that apps build this app
12. make the fcast ui like a multimedia center where it auto scan device media and stuff and smartly categorize everything like movies , series , random videos , songs , albums and all the stuff that fcast supports for both sender and receiver and integrate it with both torrents
13. i also want you to implement mpv and give all the features of it every single 1 of them i want it all so even if i dont have fcast to play i will have mpv to enjoy
14. i want you to cram mpv , fcast and torrents with quality of like features and make a multimedia center 


                                                                                              

                                                                                           
                                                                                           
