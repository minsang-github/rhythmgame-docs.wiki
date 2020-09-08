# Prerequisite hardware

ASIO-compatible hardware. While Asus Xonar AE is the only one that is officially supported by the game (as seen on ARESPEAR line of Konami gaming PCs), other ASIO capable audio devices may work. Even some high end on-board sound controllers support ASIO these days... but YMMV, of course.

Personally, I have only tested on Asus Xonar AE with the latest official drivers.

# Step by step

1. Launch PowerShell as administrator.
1. Run ```Set-ExecutionPolicy Bypass``` which allows you to run arbitrary PS scripts.
1. Download the script from https://github.com/darekasan/inf_launch_ext
1. Run the script; pick 3 (copy script file to game directory and set to new script path (recommended))
1. Launch Infinitas using the shortcut; launch the game through the browser as usual.
1. Instead of the game being launched, a PowerShell prompt will appear; pick 3 (ASIO).

## Notes

It seemed to me that the game assumes 48khz. When using 44.1khz, the game occasionally has audio glitches, delayed background music sync, or will have crackling sound - very, very minor though. To address this, I changed the following Asus's driver configuration app to 48khz:

![](https://raw.githubusercontent.com/minsang-github/rhythmgame-docs/master/res/asus_samplerate.png)


## What difference does ASIO make?

In theory, lower audio latency.

In reality - honestly, hard to perceive any difference between this and WASAPI exclusive mode.