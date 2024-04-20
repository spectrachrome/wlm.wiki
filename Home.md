Hi there! 👋

This wiki documents the process of deploying `wlm` to a Raspberry Pi Zero.

`wlm` uses [`flutter-pi`](https://github.com/ardera/flutter-pi) to take ownership of the Raspberry Pi's graphics after boot and then goes on to render the Flutter app, basically a single GUI application that runs on the level of a window manager.

## Deployment Guide

Let's get started. Make sure you have flashed and configured the SD card with the Raspbian OS and settings you want to use.

**Important: Using Flutter directly on the Pi will not work as there is no Flutter build for Linux on `arm64`. Use `flutterpi_tool`!**

### 1. Install `flutter-pi` onto your Pi

On your target device, install `cmake`, graphics, system libraries and fonts:

```
sudo apt install cmake libgl1-mesa-dev libgles2-mesa-dev libegl1-mesa-dev libdrm-dev libgbm-dev ttf-mscorefonts-installer fontconfig libsystemd-dev libinput-dev libudev-dev  libxkbcommon-dev
```

Then, update the font cache:

```
sudo fc-cache -f -v
```
