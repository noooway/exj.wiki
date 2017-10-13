Exj is written using [Kivy](https://kivy.org/#home) library, which is necessary to run the program.

On **Debian GNU/Linux**:
```bash
sudo apt-get install python2-kivy
git clone https://github.com/noooway/exj /your-folder/
cd /your-folder/exj
python main.py
```

On **Android** device:  
Currently, no precompiled package exists, and the simplest way to run the program
is by using [Kivy Launcher](https://play.google.com/store/apps/details?id=org.kivy.pygame&hl=ru).

1. Install [Kivy Launcher](https://play.google.com/store/apps/details?id=org.kivy.pygame&hl=ru) from Google Play.
2. Locate `kivy` folder on your device ( e.g. `/storage/emulated/0/kivy` ).
2. [Download Exj sources](https://github.com/noooway/exj/archive/master.zip), unpack them, and move the `exj-master` folder into `kivy` folder (some archivers create intermediate folder while unpacking; the directory containing source code is necessary).  
3. Run Kivy Launcher and select "exj". 
