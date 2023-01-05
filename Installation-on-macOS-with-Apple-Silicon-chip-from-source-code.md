_Tested on MacBook Pro with M1 chip and macOS Ventura._
# Xcode
Xcode developer tools are needed for installing Homebrew and MacPort.
Homebrew is needed for isntalling addtional libraries: jpeg-turbo, libtiff, gsl.
MacPort is needed for installing clang15 which has OpenMP and other funcionality required by this project.

1. Download and install latest Xcode from [Apple developer website](https://developer.apple.com/download/all/)
    * Installing from Mac App Store is sometimes malfunctioning
2. In shell (Terminal) run: ```xcode-select --install```

More info here: [website with instructions to install Xcode](https://guide.macports.org/#installing.xcode)

# Homebrew
Homebrew is package manager for macOS (needs Xcode).

1. In shell (Terminal) run: ```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

More info here: [website with instruction to install Homebrew](https://brew.sh/)

## Install additional libraries
ColorScreen requires several packages:
* [jpeg-turbo](https://libjpeg-turbo.org/) – ```brew install jpeg-turbo``` (run in shell)
* [libtiff](http://www.libtiff.org/) – ```brew install libtiff``` (run in shell)
* [gsl](https://www.gnu.org/software/gsl/) – ```brew install gsl``` (run in shell)

On Mac with Apple Silicon chip Homebrew installs packages into folder **/opt/homebrew/Cellar/**
_Note: During configuration it can be handy to see mac’s hidden folders_ (⇧⌘.)

# MacPorts
From [MacPorts website](https://www.macports.org/install.php) download and open installer for macOS Ventura (needs Xcode).
## Clang15
For running ColorScreen on Mac with Apple Silicon chip you need a different clang than default. You need a compiler that support OpenMP and ```-march=native```.
After installing MacPorts run in shell (Terminal): ```sudo port install clang-15```

More info here: [clang-15 MacPort website](https://ports.macports.org/port/clang-15/)

# Install Hugin
Hugin is software used by colorscreen-stich for stiching multiple shots into one image. Download and install [Hugin](https://hugin.sourceforge.io/download/).

For using colorscreen-stich you need to export _cpfind_ command to your shell.
You can do that temporarily from shell (Terminal): ```export PATH=/Applications/Hugin/tools_mac:$PATH```.
To do this permanently, you have to edit the shell profile.

For macOS Catalina and newer the default shell is **zsh**. You can edit it's config file (**~/.zshrc** or **~/.zsh_profile**) by:
```
nano ~/.zshrc
```
This creates the file and opens it, if it wasn't created before, or opens the already existing one.
Add an export line to the file:
```
export PATH=/Applications/Hugin/tools_mac:$PATH
```
Confirm the change by ⌃O, hit **Return** and close the editor by ⌃X.
Then reopen shell (Terminal) to apply the changes. If everything went good, ```echo $PATH``` should contain path to _cpfind_. You can also check it by typing `cpfind` in shell (Terminal). If _cpfind_ was not found, you can try edit the **~/.zsh_profile**, or you have bash (or other) shell and you need to apply this method on bash (or other) config files.

More info here: [Setting PATH variable](https://techpp.com/2021/09/08/set-path-variable-in-macos-guide/).


# Install ColorScreen
* Clone (or download) [ColorScreen repository](https://github.com/janhubicka/Color-Screen).
* From shell (Terminal) in the folder with source code (git repository) run following:
  * replace ```<path where to build>``` with your custom destination, where you want to have ColorScreen
```
CC="/opt/local/bin/clang-mp-15" CXX="/opt/local/bin/clang++-mp-15" CXXFLAGS="-I/opt/homebrew/include" LDFLAGS="-L/opt/homebrew/lib" ./configure --prefix=<path where to build>
make install
```


