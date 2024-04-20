Hi there! 👋

This wiki documents the process of deploying `wlm` to a Raspberry Pi Zero.

`wlm` uses [`flutter-pi`](https://github.com/ardera/flutter-pi) to take ownership of the Raspberry Pi's graphics after boot and render the Flutter app, basically a single GUI application that runs on the level of a window manager.

## Deployment Guide

Let's get started. Make sure you have flashed and configured the SD card with the Raspbian OS and settings you want to use.

**Important: Using Flutter directly on the Pi will not work as there is no Flutter build for Linux on `arm64`. Use `flutterpi_tool`!**

### 1. Install `flutter-pi`

Follow [the installation instructions in `flutter-pi`'s project README](https://github.com/ardera/flutter-pi#-building-flutter-pi-on-the-raspberry-pi) to install the utility on your Raspberry Pi. Additionally, configure the Pi with `raspi-config` as described in [this section](https://github.com/ardera/flutter-pi#-running-your-app-on-the-raspberry-pi).

... *more setup steps that are still missing*

### Run the app

The following command executes the deployed application assets folder:

```
sudo flutter-pi --release /home/n1c3/wlm_assets/wlm_assets/flutter_assets/
```

### Configure autostart

Add the line from the previous snippet to your `.bashrc` directly or create a shell script `start_wlm.sh` containg this line. In the second case, simply put `./start_wlm` into your `.bashrc`.
