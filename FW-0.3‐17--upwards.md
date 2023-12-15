## TX vs RX spans mix and max 
Outside of these ranges the center frequency is not correct

- `33KS`  = `560,000` - `4,480,000 Hz` 
- `66KS` = `1,056,000` - `8,448,000 Hz`
- `125KS` = `2,000,000` - `16,000,000 Hz` 
- `250KS` = `4,000,000` - `32,000,000 Hz` 
- `333KS` = `5,328,000` - `42,624,000 Hz` 
- `500KS` = `8,000,000` - `64,000,000 Hz` 
- `1000KS` = `16,000,000` - `128,000,000 Hz` 
- `1500KS` = `24,000,000` - `168,000,000 Hz` 
- `2000KS` = `8,000,000` - `32,000,000 Hz`
- `3000KS` = `6,000,000` - `48,000,000 Hz` 
- `4000KS` = `8,000,000` - `64,000,000 Hz` 

We would need to keep these inbounds for usefulness sake
* we should tune to minimum span for the sake of keeping FFT quick
  * DATV-Red does this automatically after a 250ms delay
  * This only happens when when we go from higher to lower TX SR
* span min and max should be added 
* span averaging from mqtt should be fixed 

## Max rx tuning range is 2147MHz?
* should be fixed please

## Detecting signal widths... works on any symbol rate
 * 125KS TX
![125KS](https://i.imgur.com/S7BlU3I.png)
 * 333KS TX
![333KS TX](https://i.imgur.com/ZyKZ85O.png)