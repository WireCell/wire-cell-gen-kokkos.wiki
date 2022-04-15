## Inputs: depos in tar files
e.g.: https://www.phy.bnl.gov/~yuhw/kokkos/sample/wire-cell-sio/pdsp/cosmic-500/1/depos.tar.bz2

## setup `WIRECELL_PATH`
```
git clone https://github.com/WireCell/wire-cell-gen-kokkos.git
git clone https://github.com/WireCell/wire-cell-toolkit.git
git clone https://github.com/WireCell/wire-cell-data.git
```

```
echo WIRECELL_PATH=<path-to-wire-cell-gen-kokkos>/cfg:<path-to-wire-cell-toolkit>/cfg:<path-to-wire-cell-data>
```

## Run
In [example](https://github.com/WireCell/wire-cell-gen-kokkos/tree/master/example), find the `wct-sim.jsonnet`
```
wire-cell -l stdout -L debug \
-V input="depos.tar.bz2" \
-V output="frames.tar.bz2" \
-c wct-sim.jsonnet
```