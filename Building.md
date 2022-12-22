# How to build Mini vMac

There are many configuration options and many different build systems supported. Please see https://minivmac.github.io/gryphel-mirror/c/minivmac/options.html for further details.

This page describes building Mini vMac for the most common platforms for general emulation use.

### ... on Ubuntu 22.04 for Windows

1. Install the prerequisites
```
sudo apt-get install mingw-w64
wget https://www.libsdl.org/release/SDL2-devel-2.0.22-mingw.tar.gz
gzip -dc SDL2-devel-2.0.22-mingw.tar.gz
cd SDL2-2.0.22
sudo make install-package arch=x86_64-w64-mingw32 prefix=/usr/x86_64-w64-mingw32
```

2. Prepare the build directory
```
git clone https://github.com/minivmac/minivmac.git
cd minivmac
ln -s /usr/bin/x86_64-w64-mingw32-gcc gcc.exe
ln -s /usr/bin/x86_64-w64-mingw32-windres windres.exe
ln -s /usr/bin/x86_64-w64-mingw32-strip strip.exe
ln -s src SRC
```

3. Configure and build
```
# we need to build the setup tool first
if [ ! -x ./setup_t ]; then
        gcc -o setup_t setup/tool.c
fi

# run setup tool to generate makefile generator
./setup_t -maintainer "egon.rath@gmail.com" \
        -homepage "https://github.com/egrath" \
        -n "minivmac-3.7-test" \
        -e mgw \
        -t wx64 \
        -m II \
        -hres 640 -vres 480 -depth 3 \
        -magnify 1 \
        -mf 2 \
        -sound 1 \
        -sony-sum 1 -sony-tag 1 \
        -speed 4 -ta 2 -em-cpu 2 -mem 8M \
        -chr 0 -drc 1 -sss 4 \
        -fullscreen 0 \
        -var-fullscreen 1 \
        -api sd2 \
        > setup.sh

# patch the setup file for Windows SDL2 issue with WinMain undefined reference
sed -i '/.*SDL\.h/i printf \"%s\\n\" \"#define SDL_MAIN_HANDLED\" \>\> \"\$\{DestFile\}\"' setup.sh

# generate makefile and build
. ./setup.sh
export PATH=$PATH:.
make clean
make -j $(nproc)
```

4. Distributing

You need at least the following two files:
```
minivmac.exe
SDL2.dll
```
The later one can be found in <code>/usr/x86_64-w64-mingw32/bin/SDL2.dll</code>