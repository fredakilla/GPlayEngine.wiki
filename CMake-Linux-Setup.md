## Install Linux (64-bit)
- Ubuntu 16.04
- Other distributions have been known to be working.

## Install Linux Dependencies

```bash
sudo apt-get install build-essential gcc cmake libglu1-mesa-dev
```

## Building
Run the following from the top-level directory of your GPlay3D repository:
```
mkdir BUILD
cd BUILD
cmake ..
make -j12 (X number should be 1.5x the number of cores you have)
```

## Running a sample (Ex. sample-browser)
Run the following from the top-level directory of your GPlayEngine repository:
```
cd BUILD/bin
./sample-browser
```