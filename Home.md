# Welcome to the DATV-Red wiki!

## Multicast support for pluto
* Change `config.txt`
* This is so that onboard `longmynd` can send to `230.0.0.2:1234`

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/c2bb87a7-660a-4ec1-b32b-959eaaace903)

* Add `gateway_eth = x.x.x.x` with you internet gateway IP
* Then reboot pluto

## Stats and settings
* Signal report suffix
* application paths for Windows and Linux 
* Radio miscellaneous
  * Rx offset
  * Tx offset

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/5829fd1d-00e2-4075-9ac7-b0b6b6b22075)

## GSE
* Setting for `DVB-GSE` operation

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/c3593e71-ab3a-4997-83fc-87c0c92c22a2)


## FFmpeg settings
* this is all settings relevant to your setup
* please change accordingly

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/ae38c22c-cde9-4248-914b-3be4cfcf512d)

## FFmpeg debugging
* `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
  * clears when you press `stop`

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/c3043126-8788-4c5d-a89e-4f51fb0c6af3)

## Linux specific 
* run `sudo ./scripts/install.sh` script
* then run `cd ffmpeg && chmod +x * && cd ..`
* `node ./npm/node_modules/node-red/red.js --settings ./.node-red/settings.js --userDir ./.node-red/`
* then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`

### Onboard longmynd controls and information
* Click signal report and `CTRL+V` paste it in chat
  * `SigReport: ZS1SCI/PlutoDVB2-0.3-14 - D3.4 - QPSK 4/5 (8.0 dB) - 499 - 10494.773 1.2m offset`


![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/a614ec85-2ead-44b5-a3d5-6a4c0b2c0924)





