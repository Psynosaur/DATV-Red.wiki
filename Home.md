# Welcome to the DATV-Red wiki!

## Multicast support for pluto
* Change `config.txt`
* This is so that onboard `longmynd` can send to `230.0.0.2:1234`. 

![1](https://github.com/Psynosaur/DATV-Red/assets/26934113/f9bf8474-ea82-4e2e-ab85-906d9fefdd9a)


* Add `gateway_eth = x.x.x.x` with you internet gateway IP
* Then reboot pluto

## Stats and settings
* Signal report suffix
* application paths for Windows and Linux 
* Radio miscellaneous
  * Rx offset
  * Tx offset

![2](https://github.com/Psynosaur/DATV-Red/assets/26934113/da284b70-22f7-4eae-81ea-c00f3d282722)

## GSE
* Setting for `DVB-GSE` operation

![3](https://github.com/Psynosaur/DATV-Red/assets/26934113/f568ba14-a47f-4282-9afd-e1c099845640)


## FFmpeg settings
* this is all settings relevant to your setup
* please change accordingly

![4](https://github.com/Psynosaur/DATV-Red/assets/26934113/ff59d636-f697-4e0b-b024-dbb7aba23f73)

## FFmpeg debugging
* `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
  * the command output in GUI clears when you press `stop` profile button

![5](https://github.com/Psynosaur/DATV-Red/assets/26934113/a42ce1c9-fe7f-47d3-98f4-6f1ffc23a6c8)

## Linux specific 
* run `sudo ./scripts/install.sh` script
* then run `cd ffmpeg && chmod +x * && cd ..`
* `node ./npm/node_modules/node-red/red.js --settings ./.node-red/settings.js --userDir ./.node-red/`
* then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`

### Onboard longmynd controls and information
* Click signal report and `CTRL+V` paste it in chat
  * `SigReport: ZS1SCI/PlutoDVB2-0.3-14 - D3.4 - QPSK 4/5 (8.0 dB) - 499 - 10494.773 1.2m offset`

![6](https://github.com/Psynosaur/DATV-Red/assets/26934113/6c522560-85c2-4058-ad96-b6d77d967150)

## USB hub used
![USB_HUB_FRONT](https://github.com/Psynosaur/DATV-Red/assets/26934113/7e954b14-abc3-4a28-b132-d6b69ad7ce0d)

![USB_HUB_BACK_edit](https://github.com/Psynosaur/DATV-Red/assets/26934113/df80838f-1be3-4872-a98b-e6212efcb6cc)

![USB OTG](https://github.com/Psynosaur/DATV-Red/assets/26934113/1d69f966-82d3-44cf-93b5-71abdf2bfa86)
