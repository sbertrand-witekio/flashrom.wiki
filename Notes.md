Testing of IS25LP128 Status Register Quad Enable

Added 2 Chip duplicating IS25LP128, one to set QE if unset, one to unset QS if set.

[IS25LP128 Changes](https://github.com/sbertrand-witekio/flashrom/commit/ae65dfedff501a1a36c984f1768d5fe213b28108)

```
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128-QE
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128-QD
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128
```