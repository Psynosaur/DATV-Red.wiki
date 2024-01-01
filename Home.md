# Welcome to the DATV-Red wiki!
* The South African army knife of all things DATV
* If you ended up here `first` please follow the [readme](https://github.com/Psynosaur/DATV-Red#setup-and-use) and then come back here.

# Motivation
DATV transmissions normally have the following programs open:
 1. OBS
 2. ~DATV-Easy/FreeStreamCoder/your own scripts (encoder)~
 3. ~Operating PlutoSDR via `HTTP`~  
 4. ~OpenTuner / Minitioune~
 5. ~QuickTune / Chat~

# FYI
* This project should act as a reference for if you would like to build your own dashboard
  * the focus is adding as much features as possible and ~`not to look pretty`~
  * web components are very portable and run almost anywhere
  * I've tried to separate as much things as possible


# **Capabilities of DATV-Red**
  * Encoding of TS data (Tx) 
  * Tuning of onboard longmynd server
    * Requires `USB hub` or `Longmynd mqtt` on local network connected to pluto broker.
    * Refer to [wiki](https://github.com/Psynosaur/DATV-Red/wiki#onboard-longmynd-controls-and-analysis-information) (Rx) 
    * Further eliminates software dependencies
  * Operation of PlutoSDR RF modulator parameters (Tx)
  * **DVB-GSE** (Tx & Rx)
    * You can view eachothers dashboard on tunnel IPs
    * Anything that can be done on a normal `LAN`...   
  * (**Windows**) Sends UDP payload to `Minitioune` software control address (Rx)
    * Tunes Minitiouner radio using `Minitioune` software
    * Tunes `WinterHill` too
    * OpenTuner support pending
  * Optional chat (QoL)
  * Optional SONOFF tasmota support (QoL)
    * HTML and MQTT support
      * Switch must be connected to pluto mqtt broker
  * Cross-platform
  * **No internet needed** also supports `FFT` from pluto rx port
    * Use onboard spectrum from pluto to tune to signals
      * Enables simple mobile operation of DATV
    * Supports seperate BATC spectrum sources
      * Requires that youu have a `Raspberry Pi 4` and an `Airspy R2`
      * Please see Tom ZR6TG's [post](https://www.zr6tg.co.za/2022/06/29/offline-oscar-100-wideband-spectrum-monitor-with-sdr) on setup

# DATV-Red visual flow chart
  ![Flow chart](https://i.imgur.com/SSPU4cL.png)

# SSH host key checking
add to .ssh/config the following, my pluto IP is `192.168.1.111`
```bash
Host 192.168.1.111
  HostName 192.168.1.111
  User root
  StrictHostKeyChecking no
```
* Windows
  *  `ssh -o UserKnownHostsFile=\\.\NUL 192.168.1.111`
* Linux 
  *  `ssh -o UserKnownHostsFile=/dev/null 192.168.1.111`

# Firmware version and DATV-Red
* There is **`NO`** support for older versions of firmware or DATV-Red, **`please do not expect support`**.
* The latest release will correlate with the latest FW from F5OEO.

## Flashing steps
* Always find the latest firmware [here](https://github.com/Psynosaur/DATV-Red/tree/main/addons/fw)
* Use the update script like this 
```bash
.\scripts\update_firmware.cmd 192.168.1.111 '..\addons\fw\PlutoDVB 0.3-22-gf41e\pluto.frm'
```
  ![update](https://i.imgur.com/V3KiXor.png)
* If coming from firmware lower than `0303` please first upgrade to [`0303`](https://www.f5uii.net/en/patch-plutodvb/)
* If you're unfamiliar with the procedure please see my [0303 to latest FW flashing walk through video](https://www.youtube.com/watch?v=g8_ktz4kCkY)

# Multicast support for pluto
* Change `config.txt`
* This is so that onboard `longmynd` can send to `230.0.0.2:1234`. 

![1](https://i.imgur.com/pxs6YPC.png)

* Add `gateway_eth = x.x.x.x` with your internet gateway IP
* Then reboot pluto

# DATV Red pages
  ## Transmission and profiles
  * Transmission section
    * All settings related to encoding and transmitiing a DATV singal
    * Clicking on signals in the spectrum tunes your setup receivers
     * Bottom signal is `longmynd`
     * Top of signal is for setup receivers
    * Left in modulator settings(radio)
    * Right is encoder settings(ffmpeg)
  ![tx](https://i.imgur.com/mpQ4iim.png)
  * Reception section
    * You can manipulate the spectrum with
    * Frequency, span, min/max, gain and averaging
    * Click on signals to tune onboard `longmynd`  
    * Set the Host IP for receiving TS stream from `230.0.0.2:1234`
  ![Rx](https://i.imgur.com/XHoxmDH.png)
  
  ## Stats and settings
  * Signal report suffix
  * Application paths for Windows and Linux 
  * Hosting URL(`http://zs1sci.com:1880/ui`)
    * Please port forward pluto IP address's `9001` and `7681` to this domain(`http://zs1sci.com:1880/ui`) on your network
    * Our remote browser instance(`http://zs1sci.com:1880/ui`) must be able to get the MQTT(9001) and FFT(7681) from pluto at this domain
  * FFT spectrum source
  * Radio miscellaneous
    * Rx offset
    * Tx offset
    * Override pluto TS input IP
    * Calibrate Tx channel frequencies
  
  ![2](https://i.imgur.com/S6yppd8.png)
  
  ## GSE
  * Setting for `DVB-GSE` operation
  
  ![3](https://i.imgur.com/VTCTS0G.png)
  
  
  ## FFmpeg settings
  * This is all settings relevant to your setup
  * Please change accordingly
  
  ![4](https://i.imgur.com/WwYvYaT.png)
  
  ## Receiver setup
  * Receiver channels galore
  * This is a `proof of concept`, we need to be able to drive as many receivers as possible from a particular spectrum 
  
  * Is driven by 
  ![RX setup](https://i.imgur.com/zsYurzn.png) 
  
  ![two_channels](https://i.imgur.com/6fM3Wgy.png)

  ## FFmpeg debugging
  * `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
    * the command output in GUI clears when you press `stop` profile button
  
  ![5](https://i.imgur.com/JtRANM3.png)
  
## Linux specific 
* run `sudo ./scripts/install.sh` script
* run `./DATV-Start.sh` 
* Then use `RTMP` or `UDP` under ffmpeg settings `INPUT CHOICE`
  
# Onboard longmynd controls and analysis information
  * Click signal report and `CTRL+V` paste it in chat
  * `SigReport: ZS1SCI/PlutoDVB2-0.3-14 - D3.4 - QPSK 4/5 (8.0 dB) - 499 - 10494.773 1.2m offset`
  * Set your PC IP address for receiving the multicast TS from `longmynd` whilst enabled
  * Audio and video buffer delays for decoded signal
    ![6](https://i.imgur.com/dO79Th4.png)
  * If singal has pluto sending NTP synced timestamps, we can calculate tx delay

  ![TS analysis](https://i.imgur.com/Ghxq23W.png)
  * We can do this by running this script
  ```powershell
  .\set_NTP_pluto.cmd 192.168.1.111 192.168.1.127
  ```
  ![GPS NTP](https://i.imgur.com/XApTMvl.png)

  ## Software client
  * You can also set up the longmynd on another local pc and have it connect to pluto broker
  * This way the pluto only has network adapter connected, for remote pluto setups.
  * So the pluto still controls the minitiouner radio since its connected to its mqtt topic and doesn't mind the different IP address
  * Please see [mqtt longmynd repo](https://github.com/Psynosaur/longmynd)
  
  ## Hardware
  * USB hub used

  ![USB_HUB_FRONT](https://i.imgur.com/5VFqCfv.png)
  
  ![USB_HUB_BACK_edit](https://i.imgur.com/DkjooOm.png)
  
  ![USB OTG](https://i.imgur.com/LoHR4Yt.png)
  
  
# Static html files
* `web/pluto_spectrum/index.html` can be ran locally by adding you pluto address and callsign to the `URL`
  * `index.html?url=192.168.1.111&call_sign=ZS1SCI`
 ![spek](https://i.imgur.com/xGwiUpo.png)
* `web/internet_spectrum/spectrum.html`
  * works separately in a browser 
  * If `DATV-Red` is running it acts as a sperate spectrum for tuning, setting tx etc., 
    * so you may disable the one in `DATV-Red` if you plan on moving things around.
  ![old_spek](https://i.imgur.com/vUeIzb2.png)
*  `web/chat.html`
   * portable chat file

* `web/constel_v2.html` can be ran locally by adding you pluto address and callsign to the `URL`
  * `constel_v2.html?pluto_url=192.168.1.111&call_sign=ZS1SCI` 

  ![constel](https://i.imgur.com/P3iQqKm.png)

* `web/constel/constel_v3.html?pluto_url=192.168.1.111&call_sign=ZS1SCI`
  * somethings work better when built from scratch

  ![Constellation v3](https://i.imgur.com/t5Or2b0l.png)
