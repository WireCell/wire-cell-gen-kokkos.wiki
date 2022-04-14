inputs: `depos.tar.bz2`
e.g.: https://www.phy.bnl.gov/~yuhw/kokkos/sample/wire-cell-sio/pdsp/cosmic-500/1/

cmd:
```
wire-cell -l stdout -L debug \
-V input="depos.tar.bz2" \
-V output="frames.tar.bz2" \
-c wct-sim.jsonnet
```