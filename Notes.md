Testing of IS25LP128 Status Register Quad Enable

Added 2 Chip duplicating IS25LP128, one to set QE if unset, one to unset QS if set
[IS25LP128 Branch](https://github.com/sbertrand-witekio/flashrom/tree/dev/is25lp128)

```
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128-QE
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128-QD
./flashrom -p ft2232_spi:type=2232H,port=B,divisor=4 -V -c IS25LP128
```