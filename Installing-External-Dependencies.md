**Clone the external dependencies repository and update submodules.**

```
git clone https://github.com/fredakilla/GPlay3D-deps.git
git submodule update --init --recursive
```

**Build using cmake.**

```
cd GPlay3D-deps
mkdir build
cd build
cmake ..
make install
```

**Copy dependencies into GPlay folder.** (We suppose that GPlay-deps folder is on same level than GPlay)
```
|- MyDocuments
  |- Gplay
  |- Gplay-deps
```

```
cd GPlay3D-deps
cp -r out/external-deps ../GPlay3D
```

_See GPlay3D-deps README for advanced build instructions._