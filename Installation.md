## Install FoxDot on macOS

The official installation instructions for FoxDot are here https://foxdot.org/installation/

Before proceeding, you need to install the pre-requirements.

### 1. Install git

There are several methods available, listed here https://git-scm.com/download/mac as a general recommendation, Xcode is not needed and homebrew is more widely used than MacPorts, so the homebrew method should be preferred. The installation instructions for homebrew are here https://brew.sh/

To make sure that it worked, open a terminal and type `git version`. The output should be similar to this:

```
$ git version
git version 2.38.1
```

### 2. Install Python <= 3.10

macOS usually ships Python 2, and sometimes Python 3. It's important to note that Python 2 should be ignored and avoided.

Given that you already used homebrew to install git, you can use it to install Python 3.10 as well. For that, run the command `brew install python@3.10`. For more details, follow this guide https://code2care.org/python/install-python-3-8-9-10-using-brew

_Notice that [FoxDot doesn't work on Python 3.11](https://github.com/Qirky/FoxDot/issues/256)!_

To make sure that it worked, open a terminal and type `python3 --version` and `python3 -m venv --help`. The output should be similar to this:

```
$ python3 --version
Python 3.10.6
$ python3 -m venv --help
usage: venv [-h] [--system-site-packages] [--symlinks | --copies] [--clear]
            [--upgrade] [--without-pip] [--prompt PROMPT] [--upgrade-deps]
            ENV_DIR [ENV_DIR ...]

Creates virtual Python environments in one or more target directories.

positional arguments:
  ENV_DIR               A directory to create the environment in.

options:
  -h, --help            show this help message and exit
  --system-site-packages
                        Give the virtual environment access to the system
                        site-packages dir.
  --symlinks            Try to use symlinks rather than copies, when symlinks
                        are not the default for the platform.
  --copies              Try to use copies rather than symlinks, even when
                        symlinks are the default for the platform.
  --clear               Delete the contents of the environment directory if it
                        already exists, before environment creation.
  --upgrade             Upgrade the environment directory to use this version
                        of Python, assuming Python has been upgraded in-place.
  --without-pip         Skips installing or upgrading pip in the virtual
                        environment (pip is bootstrapped by default)
  --prompt PROMPT       Provides an alternative prompt prefix for this
                        environment.
  --upgrade-deps        Upgrade core dependencies: pip setuptools to the
                        latest version in PyPI

Once an environment has been created, you may wish to activate it, e.g. by
sourcing an activate script in its bin directory.

```

To test that the installation works, run this script:

```python
import faulthandler
faulthandler.enable()

import tkinter
from tkinter.constants import *
tk = tkinter.Tk()
frame = tkinter.Frame(tk, relief=RIDGE, borderwidth=2)
frame.pack(fill=BOTH,expand=1)
label = tkinter.Label(frame, text="Hello, World")
label.pack(fill=X, expand=1)
button = tkinter.Button(frame,text="Exit",command=tk.destroy)
button.pack(side=BOTTOM)
tk.mainloop()
```

If it doesn't, you might need to recompile Python with Tk, or you might be affected by https://github.com/astral-sh/python-build-standalone/issues/146

### 3. Install SuperCollider
 
SuperCollider is the software FoxDot uses to generate sound. The installation instructions are here https://supercollider.github.io/downloads#mac

To make sure that it worked, open a terminal and type `sclang -v`. The output should be similar to this:

```
$ sclang -v
sclang 3.11.2 (Built from branch 'not_a_git_checkout' [na])
```

If the terminal errors with `command not found`, either 1) go to Applications and open the app from there, or 2) type `/Applications/SuperCollider.app/Contents/MacOS/sclang` in the terminal, which should open the app.

To make sure that the sound is working, run the following commands (_beware: the following code plays a loud siren noise!_)

```
s.boot;
{ SinOsc.ar(SinOsc.kr([1, 3]).exprange(100, 2e3), 0, 0.2) }.play
```

You should hear a soundwave. If you don't, then FoxDot won't work, and you should troubleshoot your audio system first. It's recommended that you ask on the SuperCollider forum https://scsynth.org/c/questions/6

### 4. Install FoxDot in SuperCollider

Finally, it's time to install FoxDot for real. First, install FoxDot in SuperCollider running `Quarks.install("FoxDot")` inside the SuperCollider GUI or terminal. The output should be similar to this:

```
$ sclang
compiling class library...
	Found 862 primitives.
	Compiling directory '/usr/share/SuperCollider/SCClassLibrary'
	Compiling directory '/usr/share/SuperCollider/Extensions'
	Compiling directory '/home/juanlu/.local/share/SuperCollider/Extensions'
	Compiling directory '/home/juanlu/.local/share/SuperCollider/downloaded-quarks/BatLib'
	Compiling directory '/home/juanlu/.local/share/SuperCollider/downloaded-quarks/FoxDot'
	numentries = 825711 / 12179250 = 0.068
	5413 method selectors, 2250 classes
	method table size 13257712 bytes, big table size 97434000
	Number of Symbols 12305
	Byte Code Size 370665
	compiled 330 files in 0.22 seconds

Info: 4 methods are currently overwritten by extensions. To see which, execute:
MethodOverride.printAll

compile done
localhost : setting clientID to 0.
internal : setting clientID to 0.
Couldn't set realtime scheduling priority 1: Operation not permitted
Class tree inited in 0.01 seconds


*** Welcome to SuperCollider 3.11.2. *** For help type ctrl-c ctrl-h (Emacs) or :SChelp (vim) or ctrl-U (sced/gedit).
Couldn't set realtime scheduling priority 1: Operation not permitted
sc3> Quarks.install("FoxDot")
Installing FoxDot
Installing BatLib
BatLib installed
FoxDot installed
-> Quark: FoxDot[27009352dc3e526501c28580fdf5b6e127c55361]
```

### 5. Install FoxDot on Python

Now, create a Python virtual environment to isolate the dependencies and install FoxDot inside of it.

```
$ python3 -m venv /Users/juanlu/foxdot_venv
$ source /Users/juanlu/foxdot_venv/bin/activate
(foxdot_venv) $ pip install foxdot
...
```

You can finally start FoxDot by doing:

```
(foxdot_venv) $ python -m FoxDot
```

Have fun!