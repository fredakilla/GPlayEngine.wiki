## Install Linux (64-bit)
- Ubuntu 16.04
- Other distributions have been known to be working.

## Install Linux Dependencies

```bash
sudo apt-get install build-essential gcc cmake libglu1-mesa-dev libogg-dev libopenal-dev libgtk2.0-dev curl libpcrecpp0:i386 lib32z1-dev
```
## Install GPlay3D External Dependencies

See: [Installing external dependencies](https://github.com/fredakilla/GPlay3D/wiki/Installing-External-Dependencies)

## Building
Run the following from the top-level directory of your GPlay3D repository:
```
mkdir build
cd build
cmake ..
make
```

## Running a sample (Ex. sample-browser)
Run the following from the top-level directory of your GPlay3D repository:
```
cd build/bin
./sample-browser
```