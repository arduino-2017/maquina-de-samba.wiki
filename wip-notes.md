# ANo

https://github.com/scottdarch/Arturo
git clone
sudo make install

# ERROR 1

alejandrok@alejandrok-R480-R431-R481 ~/Documents/Dev/maquina-de-samba⚡git:master $ sudo ano build
[sudo] password for alejandrok: 
Searching for Board description file (boards.txt)  in  ['libraries/**/hardware/**', '/home/alejandrok/Documents/Arduino/**/hardware/**', '/home/alejandrok/Arduino/**/hardware/**', '/home/alejandrok/.arduino15/**/hardware/**', '/home/alejandrok/.arduino/**/hardware/**', '/usr/local/share/arduino/**/hardware/**', '/usr/share/arduino/**/hardware/**']
FAILED
Board description file (boards.txt) not found. Searched in following places: 
  - libraries/**/hardware/**
  - /home/alejandrok/Documents/Arduino/**/hardware/**
  - /home/alejandrok/Arduino/**/hardware/**
  - /home/alejandrok/.arduino15/**/hardware/**
  - /home/alejandrok/.arduino/**/hardware/**
  - /usr/local/share/arduino/**/hardware/**
  - /usr/share/arduino/**/hardware/**

# Solucion

sudo cp -r ~/arduino-1.8.2 /usr/local/share/arduino

## paso 2

ano build
ano upload

## hairless-midi

sudo dpkg --add-architecture i386
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386

sudo apt-get install libasound2:i386
sudo apt-get install libsm6:i386
sudo apt-get install libxrender1:i386
sudo apt-get install libfontconfig1:i386
sudo apt-get install libxext6:i386

ALSA lib conf.c:3357:(snd_config_hooks_call) Cannot open shared library libasound_module_conf_pulse.so
ALSA lib seq.c:935:(snd_seq_open_noupdate) Unknown SEQ default

RtMidiIn::initialize: error creating ALSA sequencer input client object.

terminate called after throwing an instance of 'RtError'
  what():  RtMidiIn::initialize: error creating ALSA sequencer input client object.
Aborted (core dumped)

sudo apt-get install libasound2-plugins:i386

sudo ./hairless-midi

Serial<-->Midi Bridge On checked
Serial port: ttyACM0
Midi In: VMPK Output o

VMPK 
Edit->MIDI Connections->MIDI OUT Driver->ALSA
Output MIDI Connection->MIDI->Serial:0

## paso 3

https://github.com/adafruit/Adafruit_Motor_Shield_V2_Library

########################33

## hairless-midi round 2 (trying to compile on 64bits, not working, unfinished)

git clone https://github.com/projectgus/hairless-midiserial.git
cd hairless-midiserial
git submodule update --init

sudo apt-get install qt4-qmake
sudo apt-get install libasound2-dev
sudo apt-get install qt4-default
sudo apt-get install libudev-dev

make
sudo ./hairless-midiserial

########################

next.... ??

http://mkctbbq.blogspot.com.ar/2014/12/installing-ttymidi-on-ubuntu-studio.html 

########################

http://vmpk.sourceforge.net/
chmod 755 vmpk-0.6.2-linux-64bit-installer.run
sudo ./vmpk-0.6.2-linux-64bit-installer.run

#######################

#### Hydrogen configuration
channel 1
A4
channel 1
B4
Preferences->midiSystem->
midiDriver ALSA
input None
Channel 1
#### VMPK config
Enable midi input checked
Midi in driver ALSA
input midi connection Hydrogen:1
Enable midi thru on midi output checked
midi out driver ALSA
Output midi connection Midi->Serial:0
Show advanced connections checked
#### Hairless Midi<->Serial bridge
Serial midi bridge on checked
Serial port ttyACM0
Midi out not connected
midi in VMPK output:0

