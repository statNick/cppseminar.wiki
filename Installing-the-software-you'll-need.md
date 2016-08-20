# Everyone
* Install [Atom](http://atom.io)

* On the Windows Command Line (cmd) or Terminal

    After you've installed Atom run: `apm install gpp-compiler linter-gcc`

* On the Atom Console
    1. Open Atom.
    2. Press <kbd>Alt</kbd>+<kbd>Ctrl</kbd>+<kbd>I</kbd> (Windows/Linux) or <kbd>Alt</kbd>+<kbd>Cmd</kbd>+<kbd>I</kbd> (OSX)
    3. Click on *"Console"* on the top of the window that appeared from the left.
    4. Run this command: `atom.config.set('linter-gcc.execPath', 'g++')`

    <details>
        <summary>
            Hint
        </summary>
        ![Image that hints the step.](http://i.imgur.com/TJ5nIqg.png)
    </details>


* **Follow the rest of the instructions for *your* OS.**

# Windows
* Install the [compiler](https://goo.gl/2IVVuH).
* Install [Cygwin](https://cygwin.com/install.html) *(not the packages)*.

# Mac OSX
* Run (terminal): `xcode-select --install`

    Check out [this](http://goo.gl/GU6DBF) tutorial if that command did not work.

# Linux
* RHEL-based distros

    Run: `sudo dnf install gcc gcc-c++`
* Debian-based distros

    Run: `sudo apt install gcc g++`
* Arch-based distros

    Run: `sudo pacman -S gcc`
