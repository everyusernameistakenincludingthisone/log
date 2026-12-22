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

# Instruction
How the app is suppose to function -> You need to support everything to everything using every bridge , you can leave those that are not supportable by the SPECIFICATION but try to support everything

Solve these problems in the app
1. make controllers not scroll able , if i have a remote controller it has to be on fixed page i should not need to scroll to get more options and do not remove any option or feature instead optimize the mapping
2. other then portrait make another option in full screen landscape mode for every input device where the background is black and we can unlock , put the elements where we want and lock again also when we re open the app the mapping should not reset also we can swipe and change the input type while staying in this mode also the edit bar should hide automatically and we need to swipe to get that bar again to protect from misclick and not getting in the way of using the mapping
3. dont put extra text in mapping area and save space as much as possible and use that space for mapping
4. try to reduce overall space taken by ui elements as much as possible and use that for mapping
5. put guide in the app for how to use input devices , how to connect to output devices and from which bridges they can connect to and how
6. in settings at the last put which SPECIFICATION was used and which input , output and bridges use that SPECIFICATION
7. Follow all of the points in https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.txt , if you cant access it then ask the data but do not continue without reading it , this is very important


                                                                                              

                                                                                           
                                                                                           
