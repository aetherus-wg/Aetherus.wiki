## Installing Cargo
Install the Rust compiler `rustc` and building tools / package manager `cargo` using the Rustup installer, available at https://rustup.rs/, by running the command:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Loading Modules
To compile and run Aetherus, you must load a module for HDF5 and netCDF. I have managed to achieve a compiling and running build with the `netCDF/4.6.0-foss-2018a` module. This can be loaded using 
```bash
module load netCDF/4.6.0-foss-2018a
```

## Compiling
In the directory of the cloned repo, run `cargo build` to build the code, and `cargo test` to run the unit tests. Ensure that the appropriate packages are loaded when you run the code. 