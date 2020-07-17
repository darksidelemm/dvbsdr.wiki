## Dependencies
* rtl_sdr  (Grab it from your package manager?)
* leandvb - https://github.com/pabr/leansdr

## Receiving
```console
$ rtl_sdr -f 445000000 -s 2400000 - | ./leandvb --gui --inipe 2400e3 --sr 1000e3 --cr 1/2 | mplayer -cache 128 -
```