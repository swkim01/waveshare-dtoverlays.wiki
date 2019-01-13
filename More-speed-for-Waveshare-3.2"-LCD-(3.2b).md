If you have a Retropie and your waveshare 3.2" screen all set up, you probably immediately noticed, that this thing is by default very slow. The issue is the frame rate. It runs on like 2 fps or so. For proper gaming your goal is that sweet fluid 60fps.

Unfortunately this is not completely possible - I mean, you can't expect that from a cheap $20 screen - but you can get near that - except for the 3.5" model... than you can't, because it's to big and has to much pixls to process and it will always be slow and lag like hell. But if you have a 3.2", than yay, you can! For that to make happen you have to make changes to the **/boot/config.txt**.

***Here is how you do it:***

You can either do it directly on your Retropie by quitting Emulation Station via the menu or you have to:

## SSH into your Retropie

Type into your Terminal:

    ssh pi@retropie.local

Type your password (or the default one: *``raspberry``* - Beware! This does not always work for some reason, so better change the default pw and you're good to go (Hint: It's the first option in the *raspi-config menu* accessible thru Emulation Station settings)).

Next you have to:

## Change config.txt

Here for you have to open the config.txt in the nano editor as root:

    sudo nano /boot/config.txt

Now you can change stuff here. A suggestion which works is the following:

**NOTE: This is not the complete file! But the stuff to change or beware of.** *If it's not there from the beginning just put it there.*


```
# uncomment if you get no picture on HDMI for a default "safe" mode
#hdmi_safe=1

# uncomment this if your display has a black border of unused pixels visible
# and your display can output without overscan
#disable_overscan=1
```
```
# uncomment if hdmi display is not detected and composite is being output
#hdmi_force_hotplug=1
```

Here is the most important stuff happening:
```
hdmi_group=2
hdmi_force_hotplug=1
hdmi_mode=87 // I will explain below.
hdmi_cvt 320 240 60 6 0 0 0 // This is also explaint below.
global.videomode=default //I honestly don't know what this does, but it was in the settings from some guy on Youtube.
max_usb_current=1	//This will give more power to USB port.
```
*Beware, there is a setting for more SD card speed, but it causes more trouble than happiness.*

The `hdmi_mode` defines screen resolution in CEA or DMT format. You can view every mode and format and more about that [here.](https://elinux.org/RPiconfig#Video_mode_options)

The semingly random numbers behind `hdmi_cvt` surprisingly all have a reasonable and simple meaning. Each number equals (in order):

```#hdmi_cvt = <width> <height> <framerate> <aspect> <margins> <interlace> <rb>```

Further explaination:
```
#width        width in pixels
#height       height in pixels
#framerate    framerate in Hz
#aspect       aspect ratio 1=4:3, 2=14:9, 3=16:9, 4=5:4, 5=16:10, 6=15:9
#margins      0=margins disabled, 1=margins enabled
#interlace    0=progressive, 1=interlaced
#rb           0=normal, 1=reduced blanking
```
You can read more about that [here.](https://www.raspberrypi.org/forums/viewtopic.php?t=24679)

Let's go on with standard stuff:
```
# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
#hdmi_drive=2

# uncomment to increase signal to HDMI, if you have interference, blanking, or
# no display
#config_hdmi_boost=4

# uncomment for composite PAL
#sdtv_mode=2
```
*I will skip the overclocking stuff, because it's a whole 'nother topic.*

**Here we go with the speed stuff!**
```
# Uncomment some or all of these to enable the optional hardware interfaces
#dtparam=i2c_arm=on
#dtparam=i2s=on
dtparam=spi=on // This has to be on!
# HERE is the magic happening:
dtoverlay=waveshare32b:rotate=270,speed=82000000
```
Contrary to the 3.5" model with the 3.2" you can go for **a full 81000000** (yes, that are 6 zeros = 81 Million - *You don't have to awkwardly count them with your fingernails and ruin your screen. I got you covert ;)*).

*"81 Million what?"*, you may ask. Well, honestly I don't know, but it makes the screen usable fast!

Also note the `rotate=270` because otherwise you have the charging cable and audio output at the bottom.

## Issues

At the end there seems to be only an issue with scrolling on the x axis. It causes diagonal lines and weird scanlines while refreshing the screen. This phenomenon occurs every time when i.e. a white screen transitions to black. I think it's just because of the cheap parts.

Another problem is, that my hdmi gives now a 320x240 resolution and I don't know why and how to change that, but I am sure there is a solution for this (I got the feeling I overlooked something obviously).

## Conclusion

The waveshare 3.2" LCD is by far not the best screen, but *you know, when all is said and done, it makes good toast.*
