This is a performance analysis done on DATV-RED running `Node v20 LTS`.

With everything enabled, VVC is most resource intensive encoder and all GUI panels are enabled with 4 web socket connections namely:
1. Pluto spectrum => port `9001`
2. Constellation => port `9001`
3. Node-red => port `9001`
4. BATC spectrum => `wss://eshail.batc.org.uk/wb/fft`

### Test bench
![Performance analysis](https://i.imgur.com/v0axKsa.png)

### Results
![PiChart](https://i.imgur.com/kRVsXbI.png)![Table](https://i.imgur.com/FP6axOW.png)
![Results](https://i.imgur.com/BqZ3fQ1.png)

## Conclusion
It is not necessary to write a conclusion, the evidence speaks for itself.
DATV-RED should run just fine on old hardware from 5+ years ago