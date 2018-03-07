# Download and Installation

To get started using sgminer-x16r, head over [here](https://github.com/brian112358/sgminer-x16r/releases) and grab the latest release for Windows. Or if you're on Linux, you can `git clone` this repo and build it yourself!

If you're updating from a previous release, make sure to extract it into a new folder or at least delete any `.bin` files (compiled OpenCL kernels) in your directory before copying over the new release.

# Running the miner
There should be an `example.bat` file in the Windows release archive, with some basic settings to get you started. Just fill out the pool address, username, and password arguments to get started! For reference, the contents are shown below:

```
setx GPU_FORCE_64BIT_PTR=1
setx GPU_USE_SYNC_OBJECTS=1
setx GPU_MAX_ALLOC_PERCENT=100
setx GPU_SINGLE_ALLOC_PERCENT=100
setx GPU_MAX_HEAP_SIZE=100

:: Set the pool, username, and port here. All three arguments are required.
sgminer.exe -k x16r -o stratum+tcp://pool.here:port -u user -p password -I 18
:: Notes:
:: - Intensities of 18-20 usually work fine. Feel free to tweak it to your liking.
::   Note that higher intensities can sometimes lower your hashrate, since it
::   creates more work units at once; after a certain point, the work units take
::   longer to return and this will actually decrease your hashrate.
:: - If you have an integrated GPU, you might have to set the OpenCL platform
::   correctly using --gpu-platform. --gpu-platform=1 usually works here if the
::   default isn't working.
```
