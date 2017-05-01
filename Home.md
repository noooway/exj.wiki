Exj is intended to simplify the maintenance of a workout journal.

It is not bound to any particular sports or activity and tries to be 
flexible enough to serve as a substitute for the pen and paper, yet providing
some additional conveniences and automation.

With the current version of the program, it should be possible to store
a sequence of training sessions and exercises you perform. Besides, the 
functionality should be sufficient for creating and following simple
cyclic training programs.

Common gym exercises are supported out of the box, other types can be added if necessary.

The journal is saved as a JSON file which can be edited in an ordinary text
editor and easily converted to other formats of your choice.

### Installation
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

### Motivation
My initial goal for this program has been to automate the process of
construction of a training program and making easy to follow it.
One of the main requirements I have is that the programs should give predictable results,
provided one follows them.
So far, this goal has not been reached. 

### How does it work
The training journal consists of training sessions (trainings for short), each training
consists of exercises. Some additional data is also saved, such as time of the start of the training
and it's duration.

### Alternatives
todo: lots of them. add a comparison table.

### Adding New Exercises and Programs
Exercises and programs, known to Exj, are stored in json files.
It is possible to add custom exercises and programs.

To add new exercises into Exercises list, modify the following json-template:
```json
insert example
```
and place the resulting file into `exercises_and_metrics_library` folder. (Sub-folders are supported.)

Names of exercises can be arbitrary, but watch out for situation when several exercises with identical names exist.
The type of the exercise should be of the classes defined in the `exercises_and_metrics_types` folder.


A simple program is a list of trainings each one consisting of several exercises. 
In that sense, it is very close to the journal. 
To add new programs, use the following template:
```json
insert example
```
After modifications, place the resulting json file into the `simple_programs_library` folder. 
For simple programs, only names and types of exercises are essential; the details such as sets, reps and
so on are used only in the case, when no exercises with a given name and type has been found in the journal. 

### How to load journal file into python script.

To perform some advanced analysis of the journal, it is convenient to create a special script. 
To loading journal file into that script:
1) Create new folder and copy journal file:
```bash 
  mkdir your-folder
  cp /exj-folder/journals/your-journal.json /your-folder/
```

2) Copy class definitions of Journal, Training and various Exercises types.
```bash
  cp /exj-folder/{Journal.py, Training.py, Exercise.py, Metric.py} /your-folder/
  cp -r /exj-folder/exercises_and_metrics_types/ /your-folder/
  rm /your-folder/exercises_and_metrics_types/*Widget.py
```

3) Import these modules in your main program and load journal
```python
    import os.path
    from Journal import *
 
    journal_file = "your-journal.json"
    if os.path.isfile( journal_file ):            
        journal = Journal.load_journal( journal_file )
```

4) It is possible to iterate over each training and each exercises using the following construct:
```python
    for tr in journal.trainings:
        print( tr )
        for ex in tr.exercises:
            print( ex )
```