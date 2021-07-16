## prerequisites
 - Need to have access to a `Wire-Cell Toolkit` build and its dependencies.
 - Need to have access to a `Kokkos` build.

## build on cori with shifter

[Shifter usage for Cori](https://github.com/hep-cce2/PPSwork/blob/master/Wire-Cell/Shifter.md)

Within shifter container:

building script using cmake:
```bash
./build-cmake
```

## unit test

run the kokkos unit test manually:

In the source folder (one level above build)
```bash
./build/kokkos/test/test_fft 
```

Example output:
```bash
Space: N6Kokkos6OpenMPE
WIRECELL_KOKKOSARRAY_FFTW
A: init 3.049067 ms.
A dims: 2 3
WIRECELL_KOKKOSARRAY_FFTW
irep: 0 0.524948 ms.
A: nrep: 1 avg: 0.52 ms.
WIRECELL_KOKKOSARRAY_FFTW
B: init 11.097288 ms.
B dims: 4 3
WIRECELL_KOKKOSARRAY_FFTW
irep: 0 2.083998 ms.
B: nrep: 1 avg: 2.08 ms.
```

## full test running `wire-cell` as plugin of `LArSoft`

 - sample input file (referred as `g4.root` below): https://www.phy.bnl.gov/~yuhw/wire-cell-pps/kokkos-hackathon/sample/
 - in the example folder: `lar -n 1 -c sim.fcl g4.root`
