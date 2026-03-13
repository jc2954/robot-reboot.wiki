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

## Week 2

### Make flite work on WSL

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

`
pcm.!default {
    type pulse
    fallback "sysdefault"
}

ctl.!default {
    type pulse
    fallback "sysdefault"
}`

Save and exit: Ctrl+O, Enter, then Ctrl+X

To answer your question: ALSA (Advanced Linux Sound Architecture) is the core part of the Linux kernel that handles audio.
Think of it like this:  
ALSA is the "Plumbing": It’s the lowest level of the audio stack. It provides the drivers and the direct "pipes" to talk to hardware like speakers and microphones.  
The Problem: In WSL 2, there is no actual physical sound card for ALSA to talk to, which is why it gave you that "cannot find card 0" error.  
The Solution: You used a "bridge" (the .asoundrc file we made). This tells the ALSA plumbing to stop looking for a physical plug and instead pour all its audio into PulseAudio, which is the "Manager" that knows how to send that sound over to Windows.  

Summary of what ALSA does:
1. Hardware Drivers: Manages sound cards (or virtual versions of them).* 1. 
2. API: Provides the standard commands (like aplay) that programs like flite use to output sound.
3. Mixing: Allows multiple sounds to play at once (though PulseAudio usually handles the heavy lifting for this now).


In short: You don't. If paplay works for you, it is actually the superior choice for WSL 2.
The only reason you were using aplay is because your original flite command was designed to "pipe" raw audio data, and aplay is the traditional tool for catching that raw stream.  
Here is the breakdown of why you might choose one over the other:  
1. Why use paplay? (The Modern Way)
Native to PulseAudio: Since WSLg uses PulseAudio, paplay talks directly to the sound server. It’s more stable and handles "waking up" the suspended audio bridge better.  
Efficiency: It has less overhead because it doesn't have to translate through the ALSA bridge we just built.
The Catch: It is designed to play files (like .wav). It isn't naturally built to catch a "live stream" of data coming from another program as easily as aplay.  
2. Why use aplay? (The "Legacy" Way)  
Piping Raw Data: Programs like flite often output "raw" audio (just a stream of numbers) rather than a finished file. aplay is famous for its ability to take that raw mess and play it instantly using flags like -r 16000 -f S16_LE.  
Universal: Almost every Linux script written in the last 20 years uses aplay.  
The Best of Both Worlds  
Since you’ve confirmed paplay works and we’ve fixed the ALSA bridge, you can now use whichever is more convenient. If you want to keep using flite with a pipe, sticking with aplay is easiest because it handles the raw format perfectly.

**What is Flite**  
https://www.cs.cmu.edu/~awb/papers/ISCA01/flite.pdf  
http://cmuflite.org/  
https://github.com/festvox/flite  
It is from Festival Speech Synthesis System but improved from c++ to C and smaller code/data size

`flite --help  
flite: a small simple speech synthesizer  
  Carnegie Mellon University, Copyright (c) 1999-2016, all rights reserved  
  version: flite-2.2-current Sep 2018 (http://cmuflite.org)  
usage: flite TEXT/FILE [WAVEFILE]  
  Converts text in TEXTFILE to a waveform in WAVEFILE  
  If text contains a space the it is treated as a literal  
  textstring and spoken, and not as a file name  
  if WAVEFILE is unspecified or "play" the result is  
  played on the current systems audio device.  If WAVEFILE  
  is "none" the waveform is discarded (good for benchmarking)  
  Other options must appear before these options  
  --version   Output flite version number  
  --help      Output usage string  
  -o WAVEFILE Explicitly set output filename  
  -f TEXTFILE Explicitly set input filename  
  -t TEXT     Explicitly set input textstring  
  -p PHONES   Explicitly set input textstring and synthesize as phones  
  --set F=V   Set feature (guesses type)  
  -s F=V      Set feature (guesses type)  
  --seti F=V  Set int feature  
  --setf F=V  Set float feature  
  --sets F=V  Set string feature  
  -ssml       Read input text/file in ssml mode  
  -b          Benchmark mode  
  -l          Loop endlessly  
  -voice NAME Use voice NAME (NAME can be pathname/url to flitevox file)  
  -voicedir NAME Directory containing (clunit) voice data  
  -lv         List voices available  
  -add_lex FILENAME add lex addenda from FILENAME  
  -pw         Print words  
  -ps         Print segments  
  -psdur      Print segments and their durations (end-time)  
  -pr RelName Print relation RelName  
  -voicedump FILENAME Dump selected (cg) voice to FILENAME  
  -v          Verbose mode`  

**SSML**  
Speech Synthesis Markup Language (SSML) is an XML-based markup language used to control text-to-speech (TTS) output, allowing developers to fine-tune voice, pitch, rate, volume, and pronunciation for more natural, engaging, and conversational audio. It is widely used in voice apps for [Google Assistant](https://developers.google.com/assistant/df-asdk/ssml), Amazon Alexa, and Azure services.

**Pulseaudio**  

PulseAudio is a networked sound server for Linux and POSIX systems that acts as a middleware layer between applications and hardware (like ALSA) to manage audio streams. It enables advanced features like per-application volume control, software mixing, and network audio streaming. It is generally installed by default on most modern Linux distributions. 

### Run node.js
var exec = require('child_process').execSync;  (is used to create and manage subprocesses that run independently of your main application)  
var util = require('util');  
function say(something){
var command = util.format('flite "%s" -o test.wav && afplay test.wav', something)
exec(command)
}
say(process.argv[2]

echo 'this is the third hello world' >> test.txt | node tts_flite.js test.txt

**process.argv[]**  
Array Structure  
The array typically follows this standard structure:   
Index 0: The absolute path to the Node.js executable.  
Index 1: The path to the JavaScript file being executed.  
Index 2 and beyond: Any additional user-provided arguments.   

tts_labs.js read text as second parameter : node tts_labs.js "test test"
tts_labs_file.js read files including ssml: node tts_labs_file.js watson.xml

### Run Python
python3 tts_flite.py 'test this python'
### Start Python webserver 
python3 -m http.server
http://localhost:8000

## Week 3

A s**peech synthesis engine**, often called a Text-to-Speech (TTS) engine, is a software system that converts written text into spoken audio. These engines are the core technology behind virtual assistants like Siri and Alexa, as well as accessibility tools for the visually impaired. 
Core Components
Modern engines typically consist of two main parts: 
**Front-End (Text Analysis)**: Normalizes raw text (e.g., converting "$10" to "ten dollars") and breaks it into phonetic transcriptions (phonemes).  
**Back-End (Waveform Generation)**: Converts those phonemes into actual sound waves. This is where the specific "voice" is created using various synthesis methods.   

https://webaudio.github.io/web-speech-api/
<pre>
              Linguistic ______________________________Interaction Design  
                         \                             /  
   Speech Recognition     \           Voice           /  
    STT, TTS               \                         / 
   Speech Synthesis         \                       /  
                             \                     /  
</pre>

http://localhost:8000/02_STT/html/color-table/
<img width="1062" height="887" alt="image" src="https://github.com/user-attachments/assets/cac23f94-c30f-4463-8464-12dd0aa66554" />


Birthday card music: FT66T (door bell), 6T66T, BT66 IC sound chip
[How chips are made](https://youtu.be/IkRXpFIRUl4)

**ElevenLab Speech to Text**
1. Tried ElevenAPI Create Transcript API (02_STT stt_lab.js)
`var command = util.format(
  'curl -s -X POST "https://api.elevenlabs.io/v1/speech-to-text?enable_logging=true" -H "xi-api-key: %s" -F "file=%s" -F "model_id=scribe_v1" | grep "text" > text.xml', 
  APIkey, 
  data
);`
2. Create curl string and receive xml (text.xml)
3. Use tts_flit.js read out text.xml 

## Week 4

### The Future-BOT:

The project is to create a bot stick driven by Servo Motor to move up and down according to verbal commands through nodejs. The bot is impatient and likes to provide feedback.  

1. Voice interface: Web Browser  
use Web APIs SpeechRecognitin || webkitspeechRecognition for command intaking and SpeechSynthesis to output responses  
setInterval and clearInverval to control the response - change the interval timing to avoid listen to itself  

2. Node.js server serves as bridge  
socket.io to talk to browser (client)  
serialport to talk to hardware  
also use express to have easier socket.io attach to web server - web server port is important  
to check the passage of socket.emit status, F12 to network  

3. Arduino IDE receives signal    
Since the serial port is used by Arduino, serial monitor will not work. Need help from console
`const parser = arduinoPort.pipe(new ReadlineParser({ delimiter: '\r\n' }));

// THIS REPLACES YOUR SERIAL MONITOR
parser.on('data', (data) => {
    console.log('--- ARDUINO PRINTLN: ' + data);
});`  
socket.on('message_to_arduino', (data) => { -- is emit listen  

Arduino  receives  'U' and '\n'  -- so need to eliminate if (incomingChar == '\n' || incomingChar == '\r') return;  

[Video](https://youtube.com/shorts/-CLVDh-DX28?feature=share)

4. Change rotation motion to linear motion  
https://www.blinklearning.com/coursePlayer/clases2.php?idclase=54657489&idcurso=989949  
<img width="1024" height="331" alt="image" src="https://github.com/user-attachments/assets/e5f3c5c1-0033-456c-9c68-24a8caef8b61" />
4 bar rotation motion to linear motion  
<img width="850" height="475" alt="image" src="https://github.com/user-attachments/assets/d974b9a9-f876-4764-90c3-05d376e77388" />

## Final Project: Wings 

### Constraints:

**The robot must perform a task while presenting some level of autonomy.**  

The robot tilts up and down according to verbal command 

**The robot should be able to sense its environment and react accordingly.**  
The robot senses the human language 

**The robot should present some kind of interface that allows humans to interact with.**  
The current interface is the web interface and a click to avoid the machine keeping on listening

**Either the INPUT or OUTPUT of your robot should implement some use of Physical-Computing or Electronics.**  
![alt]
<img width="582" height="483" alt="Scheme-it-export-New-Project-2026-03-06-10-20" src="https://github.com/user-attachments/assets/b6e362b9-a03e-4dc2-a0c5-a24a7a42bc26" />
(url)
Use nodejs serialport package to transfer data to Arduino 

**Electronics / Computer should be concealed.**  

Use cardboard box to conceal the electronic parts but not computer itself. Need improvement on concealing web interface. Raspberry Pi should be used to have an interface. Should use fluffy material

_**The robot should have "X" - something that makes it different from others (Personality, Aesthetics, Quirkiness, etc).**_
_**Thought Starters:**_

**Can the user perceive the level of intelligence in the robot?  **  
Fake an interactive feedback perceive   

**How does the environment affect the robot's behaviors. **  
The joints position and pully distance affect the robot fly behavior  

**How does the implemented technology enhance or constrain the robot interactions?  **  

### Feedback from Professor
1 Cardboard is a meaningful way to make things not only prototyping  
2. Can create all different interesting animals with the string wires  
3. Voice interface needs improvement to interactive with physical bot  
4. Raspberry Pi is good to try but may not be the only solution to cancel the machine look. PC can be used but should find a way to hide  









 
 