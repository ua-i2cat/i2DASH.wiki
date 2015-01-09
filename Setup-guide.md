# **Environment**

The environment requirements to correctly install and deploy i2DASH are:
* Ubuntu 14.04 x64
* g++4.8 compiler
* It is highly recommended to uninstall _apt_ versions of:
    * Libav libraries (libavutil, libavformat, libavcodec, libavfilter, libavdevice, libswscale, libavresample)
    * x264 (libx264-dev)

NOTE: default (and recommended) installation path is _/usr/local/_

# **Third-party libraries**
## FFMPEG
**Basic dependencies**

    sudo apt-get update
    sudo apt-get -y install git cmake autoconf automake build-essential libass-dev libtheora-dev libvorbis-dev

**Yasm**

    wget http://www.tortall.net/projects/yasm/releases/yasm-1.3.0.tar.gz
    tar xzvf yasm-1.3.0.tar.gz
    cd yasm-1.3.0
    ./configure
    make
    sudo make install

**x264**

    git clone git://git.videolan.org/x264.git
    cd x264
    ./configure --enable-shared
    make
    sudo make install

**libmp3lame**

    sudo apt-get install libmp3lame-dev

**libopus**

    sudo apt-get install libopus-dev

**libvpx**

    sudo apt-get install libvpx-dev

**FFMPEG**

    wget http://ffmpeg.org/releases/ffmpeg-2.4.1.tar.bz2
    tar xjvf ffmpeg-2.4.1.tar.bz2
    cd ffmpeg-2.4.1
    ./configure --extra-libs="-ldl" --enable-gpl --enable-libass --enable-libtheora --enable-libvorbis \
    --enable-libx264 --enable-nonfree --enable-shared --enable-libopus --enable-libmp3lame \
    --enable-libvpx
    make
    sudo make install

# **i2DASH**

    git clone https://github.com/ua-i2cat/i2DASH.git
    cd i2DASH
    autoreconf --install
    ./configure
    make
    sudo make install
