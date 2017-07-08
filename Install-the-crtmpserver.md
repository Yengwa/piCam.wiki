STEP 9: Install the crtmpserver
sudo aptitude install crtmpserver

STEP 10: Backup default crtmpserver file
sudo cp /etc/crtmpserver/applications/flvplayback.lua /etc/crtmpserver/applications/flvplayback.lua.bakORIGINAL

STEP 11: Edit flvplayback.lua file
Open the file in nano editor:
sudo nano /etc/crtmpserver/applications/flvplayback.lua

STEP 12: Save and Exit <br />
Ctrl O <br />
Enter <br />
Ctrl X <br />

To be clear, you press the Control key and the letter “O” at the same time. Then press the enter key. Then press the Control and “X” key at the same time.

STEP 13: Restart crtmpserver <br />
sudo /etc/init.d/crtmpserver restart