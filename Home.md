# Welcome to the DATV-Red wiki!
* The South African German army knife of all things DATV
* This project was build out of curiosity and brute force will :)

# Prerequisite
* Latest PlutoDVB2 [firmware](https://github.com/F5OEO/plutosdr-fw/releases)
* Please see [flashing steps](https://github.com/Psynosaur/DATV-Red/wiki#flashing-steps)

# Setup and use
1. Download [latest release](https://github.com/Psynosaur/DATV-Red/releases) and extract to folder `DATV-Red`

2. Open the `DATV-RED.exe` on windows or `./DATV-Start-Linux.sh` on Linux

3. Fill in pluto IP and callsign when prompted

   ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/00e838cb-3d4e-4fe0-b610-449a343060ef)![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/7192efc2-e02d-4e60-9332-be3d219206c0)

   If you missed this prompt or cancelled, please click the setup button again.

   ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/ecfb21b7-e148-4ab2-a497-0495d5fd14a7)

   If all went well the mqtt parameters will be set and the pluto will restart, wait about 15s

   ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/37f20566-e88c-4b93-9b5a-59f16466f469)
 
5. Please refer to the [Wiki](https://github.com/Psynosaur/DATV-Red/wiki) for more setup details

6. You will see the default view, please toggle the radio buttons to enable and disable UI components to your liking.

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/0a73d0de-1e29-4694-8d71-54c29df8c3aa)

# Motivation
DATV transmissions normally have the following programs open:
 1. OBS(Presentation layer)
 2. DATV-Easy/FreeStreamCoder/your own scripts (encoder)
 3. Browser page for PlutoSDR 
 4. OpenTuner / Minitioune 
 5. QuickTune / Chat

DATV-RED tries to combine most of these functionalities into one interface.

![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/3b5cfbf0-fee6-411f-8702-98e6d7612532)

# **Capabilities of DATV-Red**
  * Encoding of TS data (Tx) 
  * Tuning of onboard longmynd server
    * Requires `USB hub` or `Longmynd mqtt` on local network connected to pluto broker.
    * Refer to [wiki](https://github.com/Psynosaur/DATV-Red/wiki#onboard-longmynd-controls-and-analysis-information) (Rx) 
    * Further eliminates software dependencies
  * Operation of PlutoSDR RF modulator parameters (Tx)
  * **DVB-GSE** (Tx & Rx)
    * You can view each others dashboard on tunnel IPs
    * AV1 QSO's using SRT 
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
    * Supports separate BATC spectrum sources
      * Requires that you have a `Raspberry Pi 4` and an `Airspy R2`
      * Please see Tom ZR6TG's [post](https://www.zr6tg.co.za/2022/06/29/offline-oscar-100-wideband-spectrum-monitor-with-sdr) on setup

# DATV-Red visual flow chart
  ![Flow chart](https://i.imgur.com/SSPU4cL.png)

# First steps
  * Calibrate the rx table, so that if you click on the spectrum bars it has the right frequencies in modulator channel dropdown
  * ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/094dde79-4910-43cc-8a22-fce293a8f995)
  * It take about three seconds, stepping through all known frequencies 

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

## Flashing steps
* Always find the latest firmware [here](https://github.com/F5OEO/plutosdr-fw/releases)
* Use the update script like this using pluto `IP Address` and `path` to FW file
```bash
.\scripts\update_firmware.cmd 192.168.1.111 '.\pluto.frm'
```
  ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/0960ad3c-c1c7-4c77-a504-09f89a4e4e25)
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
    * All settings related to encoding and transmitting a DATV signal
    * Clicking on signals in the spectrum tunes your setup receivers
     * Bottom signal is `longmynd` (marked with RX)
     * Top of signals is for setup receivers (marked with CH1)
    * Left in modulator settings(radio)
    * Right is encoder settings(ffmpeg)
  ![tx](https://i.imgur.com/BKYic9Z.png)
  * Reception section
    * Signal reports
    * Chat window
    * View constellation of received signal
  ![Rx](https://i.imgur.com/it98QX1.png)
  * Local spectrum
    * You can manipulate the spectrum with
    * Frequency, span, min/max, gain and averaging
    * Click on signals to tune onboard `longmynd`  
    * Set the Host IP for receiving TS stream from `230.0.0.2:1234`
  ![spectrum](https://i.imgur.com/1M93GQ7.png)
  
  
  ## Paths and radio settings
  * Signal report suffix
  * Application paths for Windows and Linux 
  * Hosting URL(`http://zs1sci.com:1880/ui`)
    * Please port forward pluto IP address's `9001` and `7681` to this domain(`http://zs1sci.com:1880/ui`) on your network
    * Our remote browser instance(`http://zs1sci.com:1880/ui`) must be able to get the MQTT(9001) and FFT(7681) from pluto at this domain
  * Radio miscellaneous
    * Rx offset
    * Tx offset
    * Override pluto TS input IP
    * Calibrate Tx channel frequencies
  
  ![2](https://i.imgur.com/6gn07ga.png)
  
  ## GSE
  * Setting for `DVB-GSE` operation
  
  ![GSE](https://i.imgur.com/eivffgN.png)
  
  
  ## Encoder advanced v4
  * Find Devices button **only works on Windows**
  * This is all settings relevant to your setup
  * Please change accordingly  
  ![encoders](https://i.imgur.com/3jdjRgw.png)

  * Codec options are available in the terminal with the `Encoder options` button
  ![image](https://github.com/Psynosaur/DATV-Red/assets/26934113/3847d149-80e2-4641-bac3-dd200d837712)

  ## UI-Controls
  * Allowed control of UI elements, so that you can set it up for your needs
  ![UI](https://i.imgur.com/z82qoqd.png)

  ## Receiver setup
  * Receiver channels galore
  * This is a `proof of concept`, we need to be able to drive as many receivers as possible from a particular spectrum 
  
  * It is driven by clicking on the BATC spectrum
  ![RX setup](https://i.imgur.com/ytZoA7g.png) 
  
  ![two_channels](https://i.imgur.com/6fM3Wgy.png)

  ## Transport Stream analysis 
  ![ts](https://i.imgur.com/CPbuDj5.png)
  
  ## Dependencies
  * Software used with DATV-Red
  ![Dep](https://i.imgur.com/q2fQuDv.png)

# FFmpeg debugging
* `ffmpeg` command for debugging why it might not work, copy and paste in `project root` to see `ffmpeg` error...
* the command output in GUI clears when you press `stop` profile button
 
![5](https://i.imgur.com/JtRANM3.png)
  
# Linux specific 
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

# Thanks
Batch files previously used in this project were from DL5OCD Michael and his [DATV-NotSoEasy project](https://groups.io/g/plutodvb/message/257)

Node Red flows inspired by project from PE2JKO [from this post](https://www.pg540.org/wiki/index.php/RFE_for_PlutoDVB2)