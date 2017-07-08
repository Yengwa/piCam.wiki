STEP 14: Remove ffmpeg

We need to make sure we have a clean copy of ffmpeg, so safest thing to do is un-install it in case an old version is on your pi.
sudo aptitude remove ffmpeg

STEP 15: Intall Latest git-core and ffmpeg software
sudo apt-get install git-core
and then:
cd /usr/src
and then:
sudo chown `whoami`:users ffmpeg
and then:
sudo git clone git://source.ffmpeg.org/ffmpeg.git ffmpeg
and then:
cd ffmpeg
and then:
sudo ./configure
STEP 16: Now Make and Install the software:

These two commands will take a while. After inputting the commands go and get some coffee.
sudo make
Apache

sudo make install

