# Welcome to the DATV-Red wiki!

## Multicast support for pluto
* Change `config.txt`

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/c2bb87a7-660a-4ec1-b32b-959eaaace903)
* Add `gateway_eth = x.x.x.x` with you internet gateway IP

## FFmpeg settings
* this is all settings relevant to your setup
* please change accordingly
![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/c27a48a7-de28-48c6-9d4d-4f2e5fc74874)

## Linux specific 
* run `sudo ./scripts/install.sh` script
* then run `cd ffmpeg && chmod +x * && cd ..`
* `node ./npm/node_modules/node-red/red.js --settings ./.node-red/settings.js --userDir ./.node-red/`
* then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`

### Onboard longmynd controls and information
![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/a614ec85-2ead-44b5-a3d5-6a4c0b2c0924)





