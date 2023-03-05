## WEB Board Uploader consists of three parts:
1. web panel uploading
2. uploading backup
3. setting the initial Wi-Fi connection credentials

![fig1](https://user-images.githubusercontent.com/4333855/222948423-d6ae0c08-4265-4cf4-80b2-34911b8b151f.png)
---
## Possible situations:
### Firmware is fresh, Uploader is open from PC
- select ALL files from yoRadio/data/www/ using the form [1]
- if you have saved files playlist.csv or wifi.csv, select them using form [2]
- click the "Upload Files" button
- wait for the module to restart
- if you didn't upload file wifi.csv in the previous step, continue configuration at ht<span>tp://</span>192.168.4.1/
---
### Firmware is fresh, Uploader is open from the phone
- enter wifi settings using form [3]
- click the "Save Credentials" button
- wait for the module to restart
- continue the setup by connecting to the ёradio from a PC (see below)
---
### Updating board files, the uploader is open from the computer
- select ALL files from yoRadio/data/www/ using the form [1]
- if you have saved files playlist.csv or wifi.csv, select them using form [2]
- click the "Upload Files" button
- press Ctrl-F5 in Browser
---
## How to open WEB Board Uploader?
- Firmware is fresh - Uploader will open automatically
- Your firmware is newer than v0.9.000 - go to Settings >> System >> Update >> Board
- You have updated the firmware on the v0.9.000 from an older one - go to http://\<yoradioipaddress\>/webboard