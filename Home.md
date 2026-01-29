## Week 1

[Try command line](https://learnpythonthehardway.org/book/appendixa.html)

**Linux/Mac**
pushd, popd, less, cat, xargs, find, grep, aprops, export

find /tmp -name '*.tmp' -print0 | xargs -0 rm (This uses the -0 option to safely handle filenames that contain spaces or special characters.)  
echo dir1 dir2 dir3 | xargs -I {} cp file.txt {} (This command copies file.txt to dir1, dir2, and dir3 sequentially.)



**Powershell**
more, type, forfiles, dir -r, select-string, help, help-crt, set, runas

**More command**
cut, tr, wc, curl, sort - ~adsf$ more robot.txt | cut -d ' ' -f 2 >> robot2.txt

Make flite work on WSL:

Found out my Ubuntu is installed as WSL 1. WSL 2 has built in WSLg (Windows Subsystem for Linux GUI), which has a built-in audio server and requires zero manual IP configuration.

wsl -l -v
Download VcXsrv has security issue
wsl --update  
wsl --shutdown  
ls -la /mnt/wslg/PulseServer (check the bridge)  
Install and use Pulse control tool to check  
sudo apt update && sudo apt install pulseaudio-utils -y  
pactl set-sink-mute @DEFAULT_SINK@ 0  
pactl set-sink-volume @DEFAULT_SINK@ 100%  
pactl list sinks short (found RDPSINK was suspended means the audio driver is ready but in "sleep")  
pactl suspend-sink 1 0 (wake up)  
paplay /usr/share/sounds/alsa/Front_Center.wav (native Pulseaudio Player works)  

Error 
aplay /usr/share/sounds/alsa/Front_Center.wav  
ALSA lib confmisc.c:855:(parse_card) cannot find card '0'  
Since you confirmed PulseAudio (paplay) works, just need to tell ALSA to use PulseAudio as its "sound card."  
sudo apt update && sudo apt install libasound2-plugins -y  
nano ~/.asoundrc  

`text
pcm.!default {
    type pulse
    fallback "sysdefault"
}

ctl.!default {
    type pulse
    fallback "sysdefault"
}`

Save and exit: Ctrl+O, Enter, then Ctrl+X





