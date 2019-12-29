To build a riban fluidbox on Raspberry Pi with PCM5102 I2S audio interface:

##  OS - Raspbian Buster Lite
* Download image from: https://downloads.raspberrypi.org/raspbian_lite_latest
* Write to uSD:
  * Windows: https://etcher.io
  * Linux: dd if=rasbian-image of=/dev/sdx
  * Add a file named 'ssh' to the boot partion
* Boot Raspberry Pi
* Remote login:
  * ssh pi@raspberrypi.local
  * password: raspberry
* sudo raspi-config
  * Change password
  * Change hostname: fluidbox1
  * Disable serial console, enable serial port
  * Update
* Soundcard and audio
  * sudo vi /boot/config.txt
    * #dtparam=audio=on
    * dtoverlay=hifiberry-dac
  * sudo vi /etc/security/limits.conf
    * @audio - rtprio 90
    * @audio - nice -10
    * @audio - memlock 500000
  * sudo reboot

* MIDI
  * sudo apt install midisport-firmware
* Development tools
  * sudo apt install git cmake build-essential

## Fluidsynth
* cd ~
* sudo apt install libglib2.0-dev libasound2-dev libsndfile1-dev libreadline-dev
* git clone https://github.com/FluidSynth/fluidsynth.git
* cd fluidsynth
* git checkout v2.1.0
* mkdir build
* cd build
* cmake ..
* make
* sudo make install
		
## pyfluidsynth
* cd ~
* git clone https://github.com/riban-bw/pyfluidsynth.git
* cd pyfluidsynth
* git checkout fs2.1
* sudo apt install python3-pip
* sudo pip3 install setuptools
* sudo python3 setup.py install

## fluidbox
* cd ~
* git clone https://github.com/riban-bw/fluidbox.git
* cd fluidbox
* sudo pip3 install tornado
* sudo apt install fluid-soundfont-gm fluid-soundfont-gs opl3-soundfont timgm6mb-soundfont
* sudo cp fluidbox.service /etc/systemd/system
* sudo systemctl enable fluidbox.service
* sudo reboot

Fluidbox should start, automatically connect any MIDI inputs to the synth engine, start a web server on port 8000 and play the selected soundfont when MIDI input received.