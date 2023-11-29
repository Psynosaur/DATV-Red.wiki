# Welcome to the DATV-Red wiki!
* the army knife of all things DATV

## Multicast support for pluto
* Change `config.txt`
* This is so that onboard `longmynd` can send to `230.0.0.2:1234`. 

![1](https://i.imgur.com/pxs6YPC.png)


* Add `gateway_eth = x.x.x.x` with you internet gateway IP
* Then reboot pluto

## Stats and settings
* Signal report suffix
* application paths for Windows and Linux 
* Radio miscellaneous
  * Rx offset
  * Tx offset

![2](https://i.imgur.com/nckxClA.png)

## GSE
* Setting for `DVB-GSE` operation

![3](https://i.imgur.com/JmxtO7z.png)


## FFmpeg settings
* this is all settings relevant to your setup
* please change accordingly

![4](https://i.imgur.com/O2urUvi.png)

## FFmpeg debugging
* `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
  * the command output in GUI clears when you press `stop` profile button

![5](https://i.imgur.com/JtRANM3.png)

## Linux specific 
* run `sudo ./scripts/install.sh` script
* run `./DATV-Start.sh` 
* then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`

### Onboard longmynd controls and information
* Click signal report and `CTRL+V` paste it in chat
  * `SigReport: ZS1SCI/PlutoDVB2-0.3-14 - D3.4 - QPSK 4/5 (8.0 dB) - 499 - 10494.773 1.2m offset`

![6](https://i.imgur.com/8gP4QSl.png)

## USB hub used
![USB_HUB_FRONT](https://i.imgur.com/5VFqCfv.png)

![USB_HUB_BACK_edit](https://i.imgur.com/DkjooOm.png)

![USB OTG](https://i.imgur.com/LoHR4Yt.png)


## Currently in development
* receiver channels galore

![nine_channels](https://i.imgur.com/XeUo4OL.png)

* is driven by `receivers.json` file

![receivers.json](https://i.imgur.com/p9eu1ij.png)

* Changes are applied by reloading the GUI page with `F5` 

![two_channels](https://i.imgur.com/6fM3Wgy.png)