## 1. Install dependencies

```bash
brew install pkg-config cmake ncurses
```

For video support (using FFMpeg library LIBAV), also do:

```bash
brew install ffmpeg --build-from-source
```

## 2. Clone repository and submodules 

```bash
git clone https://github.com/patriciogonzalezvivo/glslViewer.git
cd glslViewer
git submodule init
git submodule update
```

## 3. Compile

```bash
mkdir build
cd build
cmake ..
make
sudo make install
```

If you get a Segmentation fault error [try this](https://github.com/patriciogonzalezvivo/glslViewer/issues/294#issuecomment-1294395521)
