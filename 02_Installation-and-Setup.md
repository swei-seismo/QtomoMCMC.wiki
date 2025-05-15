## a. Docker Option
### For Docker users:
- Pull the image `geronimorz/qtomomcmc-env:latest`
> ```bash
> docker pull geronimorz/qtomomcmc-env:latest
- Run the container with the current directory mounted:
> ```bash
> docker run -it --rm -v "$PWD":/app -w /app geronimorz/qtomomcmc-env bash

### For Singularity users:
- Pull the image `geronimorz/qtomomcmc-env:latest`
> ```bash
> singularity pull docker://geronimorz/qtomomcmc-env
- Run the container with the current directory mounted:
> ```bash
> singularity shell qtomomcmc-env_latest.sif

### Tips
* Use ```bash``` for terminal commands.
* Use ```julia``` for Julia code
## b. Manual Setup
### List of Julia packages to install
> ```Julia
> using Pkg
> Pkg.add([
>     "CSV",
>     "DataFrames", 
>     "DelimitedFiles",
>     "Distributed", 
>     "Distributions", 
>     "Glob", 
>     "HDF5", 
>     "Interpolations", 
>     "JLD", 
>     "MAT", 
>     "NearestNeighbors", 
>     "Plots", 
>     "Random", 
>     "ScatteredInterpolation", 
>     "Statistics", 
>     "StatsBase", 
>     "StatsPlots", 
>     "YAML" 
> ])
### Recommended Julia Version
**Julia 1.8.0 or later** is recommended.

QtomoMCMC has been tested on versions up to 1.11.5.

**Note**: Some packages (e.g., HDF5, JLD, MAT, NearestNeighbors) may require system libraries to build correctly, especially if installing Julia packages manually.
