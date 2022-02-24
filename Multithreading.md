Change how many APAs are to be simulated in the sim.fcl
```
# [1,6] for PDSP
napa: 6
```

Running with LArSoft:
```
lar -j <n_max_thread> -c ...
```

Running in wire-cell standalone mode:
```
wire-cell -t <n_max_thread> -c ...
```