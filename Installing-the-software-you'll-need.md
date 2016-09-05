To begin, install [Atom](https://atom.io), the text editor we'll be using.
Then scroll to the instructions for your specific OS.

# Windows
* Install the [compiler](https://goo.gl/2IVVuH).
* Install [Cygwin](https://cygwin.com/install.html) *(no packages)*.
* **Follow [these instructions](#everyone).**

# Mac OSX
* Install Atom's Shell Commands.

    <details>
        <summary>
            Hint
        </summary>
        ![Image that hints this step.](http://i.imgur.com/viTrmO6.png)
    </details>
* Run (terminal): `xcode-select --install`

* Install Homebrew by running:

        /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

* Install gcc by running `brew install gcc`
* Copy the summary path from the installation of gcc.

    <details>
        <summary>
            Hint
        </summary>
        ![Image that hints this step.](http://i.imgur.com/2Abv8RW.png)
    </details>

* Run `cd <paste the above here>/bin/; ln -s gcc-6 gcc;`
* **Follow [these instructions](#everyone).**

# Linux
* Install the compiler:
    * RHEL-based distros: `sudo dnf install gcc gcc-c++`
    * Debian-based distros: `sudo apt install gcc g++`
    * Arch-based distros: `sudo pacman -S gcc`
* **Follow [these instructions](#everyone).**

# Everyone

* On the Windows Command Line (cmd) or Terminal:

    After you've installed Atom run: `apm install gpp-compiler linter-gcc`

* On the Atom Console:
    1. Open Atom.
    2. Press <kbd>Alt</kbd>+<kbd>Ctrl</kbd>+<kbd>I</kbd> (Windows/Linux) or <kbd>Alt</kbd>+<kbd>Cmd</kbd>+<kbd>I</kbd> (OSX)
    3. Make sure *"Console"* is selected on the top of the window that appeared from the right.
    4. Run this command: `atom.config.set('linter-gcc.execPath', 'g++')`

    <details>
        <summary>
            Hint
        </summary>
        ![Image that hints this step.](http://i.imgur.com/TJ5nIqg.png)
    </details>

    5. Restart Atom.
