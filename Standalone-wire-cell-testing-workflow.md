## Install `wire-cell-toolkit`
This could be done in many ways, I am currently using `spack`
```
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
. spack/share/spack/setup-env.sh
which spack
git clone https://github.com/WireCell/wire-cell-spack.git wct-spack
spack repo add wct-spack
spack install wire-cell-toolkit
```

This took hours to finish on my workstation. Good time to read some papers.

check if `wire-cell-toolkit` is installed
```
spack list | grep wire-cell-toolkit
```
or
```
spack find --deps wire-cell-toolkit
```
Load `wire-cell-toolkit`
```
spack load wire-cell-toolkit@0.21.0
which wire-cell
```

## Install Kokkos
This section is under development.
My Kokkos installation:
```
srcdir=/home/yuhw/Kokkos/kokkos
path_to_install=/home/yuhw/sl7/kokkos
path_to_compiler=`which g++`
path_to_compiler=/home/yuhw//Kokkos/kokkos/bin/nvcc_wrapper
cmake $srcdir \
  -DCMAKE_INSTALL_PREFIX=$path_to_install \
  -DCMAKE_CXX_COMPILER=$path_to_compiler \
  -DCMAKE_POSITION_INDEPENDENT_CODE=On \
  -DKokkos_CXX_STANDARD=14 \
  -DKokkos_ENABLE_SERIAL=On \
  -DKokkos_ENABLE_OPENMP=On \
  -DKokkos_ENABLE_CUDA=On \
  -DKokkos_ARCH_TURING75=On \
  -DKokkos_ENABLE_CUDA_LAMBDA=On \
```

## Compile wire-cell-gen-kokkos
This section is under development.

## Inputs: depos in tar files
e.g.: https://www.phy.bnl.gov/~yuhw/kokkos/sample/wire-cell-sio/pdsp/cosmic-500/1/depos.tar.bz2

## setup `WIRECELL_PATH`
```
git clone https://github.com/WireCell/wire-cell-gen-kokkos.git
git clone https://github.com/WireCell/wire-cell-toolkit.git
git clone https://github.com/WireCell/wire-cell-data.git
```

```
export WIRECELL_PATH=<path-to-wire-cell-gen-kokkos>/cfg:<path-to-wire-cell-toolkit>/cfg:<path-to-wire-cell-data>
```

## Run
In [example](https://github.com/WireCell/wire-cell-gen-kokkos/tree/master/example), find the `wct-sim.jsonnet`
```
wire-cell -l stdout -L debug \
-V input="depos.tar.bz2" \
-V output="frames.tar.bz2" \
-c wct-sim.jsonnet
```

## Check output results
 - follow [this](https://github.com/WireCell/wire-cell-python#readme) to install `wire-cell-python`
 - use similar cmds below to to visual checks in 2D or more detailed comparisons in 1D:
```
wirecell-plot frame -n wave in.tar.bz2 out.pdf --interactive # 2D visual check
wirecell-plot wave-comp in1.tar.bz2 in2.tar.bz2 out.pdf --interactive # 1D comparison
````