# Welcome to the DATV-Red wiki!
* The `South African German` army knife of all things DATV

## Flashing steps
* If coming from firmware lower than `0303` please first upgrade to `0303`
* Then update to this latest beta firmware

## Multicast support for pluto
* Change `config.txt`
* This is so that onboard `longmynd` can send to `230.0.0.2:1234`. 

![1](https://i.imgur.com/pxs6YPC.png)


* Add `gateway_eth = x.x.x.x` with your internet gateway IP
* Then reboot pluto

## Stats and settings
* Signal report suffix
* Application paths for Windows and Linux 
* Radio miscellaneous
  * Rx offset
  * Tx offset

![2](https://i.imgur.com/nckxClA.png)

## GSE
* Setting for `DVB-GSE` operation

![3](https://i.imgur.com/JmxtO7z.png)


## FFmpeg settings
* This is all settings relevant to your setup
* Please change accordingly

![4](https://i.imgur.com/O2urUvi.png)

## FFmpeg debugging
* `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
  * the command output in GUI clears when you press `stop` profile button

![5](https://i.imgur.com/JtRANM3.png)

## Linux specific 
* run `sudo ./scripts/install.sh` script
* run `./DATV-Start.sh` 
* Then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`

### Onboard longmynd controls and information
* Click signal report and `CTRL+V` paste it in chat
  * `SigReport: ZS1SCI/PlutoDVB2-0.3-14 - D3.4 - QPSK 4/5 (8.0 dB) - 499 - 10494.773 1.2m offset`

![6](https://i.imgur.com/8gP4QSl.png)

## USB hub used
![USB_HUB_FRONT](https://i.imgur.com/5VFqCfv.png)

![USB_HUB_BACK_edit](https://i.imgur.com/DkjooOm.png)

![USB OTG](https://i.imgur.com/LoHR4Yt.png)


## Currently in development
* Receiver channels galore
* This is a `proof of concept`, we need to be able to drive as many receivers as possible from a particular spectrum 

![nine_channels](https://i.imgur.com/XeUo4OL.png)

* Is driven by `receivers.json` file

![receivers.json](https://i.imgur.com/p9eu1ij.png)

* Changes are applied by reloading the GUI page with `F5` 

![two_channels](https://i.imgur.com/6fM3Wgy.png)

* Narrowband transponder spectrum from Pluto RX port

![rx spectrum](https://i.imgur.com/C2ATMaA.png)
![tuning rx](https://i.imgur.com/IUaElqR.png)
![Current layout](https://i.imgur.com/ubicI5g.png)

![DB4ZW_Peter](https://i.imgur.com/MOPln2z.png)