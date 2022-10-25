## Requirements

### Linux Kernel >= 5.11.x
Older kernels technically work, but most people experience a lot of audio stutter and skipping on older kernels.

### PulseAudio
PulseAudio is being phased out of a lot of distributions (in favour of Pipewire), but is a requirement for this script. Do not run this script if you're on a Pipewire based system.

To check, run `pactl info | grep 'Server Name'`, if the output reads `PulseAudio (on PipeWire x.xx.xx)`, do not run this script.

### JACK2 and pulseaudio-module-jack
The required packages are installed during the installation

## Installation

#### Download the `install.sh` script, and execute it:
These commands must be executed in the console. To do this, open the terminal, paste the following lines and press enter:
```
wget https://github.com/GoXLR-on-Linux/goxlr-on-linux/raw/main/install.sh
sudo chmod +x ./install.sh
./install.sh
```

## Usage
If you've set the script to run on startup, everything should work out of the box.