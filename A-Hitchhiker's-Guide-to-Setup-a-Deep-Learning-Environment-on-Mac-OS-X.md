> From Zero to Hero - [Achilles Rasquinha](https://github.com/achillesrasquinha)

<p align="justify">
To the best of my knowledge, this will be the only page you'd ever require to setup a Deep Learning environment right from scratch. This script also believes to be a foolproof setup to have a Deep Learning environment setup on your system. <b>In case if you run into some problems, feel free to raise an issue <a href="https://github.com/achillesrasquinha/Practical-Deep-Learning/issues">here</a></b>.
</p>
<p align="justify">
<b>NOTE:</b> To see if your Mac OS X version has been tested for the following script, check <a href="#tried-and-tested">here</a>. You're free to revise this page in order to add your Mac OS X version if you're successful with this script too (<em>psst</em>, helps others).
</p>

### Installation

First, open your Terminal (Finder > Go (Menu Bar) > Utilities > Terminal)
* Install Xcode command-line tools
```console
$ xcode-select --install
```

<p align="justify">
When you execute the above command, a pop-up window will appear. Click on <b>Install</b> and then accept the terms and conditions (by clicking on <b>Agree</b>). Once downloaded and installed, click on <b>Done</b>.
</p>

#### Brewing

* Install [Homebrew](https://brew.sh/) - Mac OS X's package manager <br/> (Requires [Ruby](https://www.ruby-lang.org/en/downloads/) installed. To our luck, Ruby comes packaged with most Mac OS X systems)
> *On OS X El Capitan, Yosemite, Mavericks, and macOS Sierra, Ruby 2.0 is included. OS X Mountain Lion, Lion, and Snow Leopard ship with Ruby 1.8.7* - Ruby Lang [Documentation](https://www.ruby-lang.org/en/documentation/installation/#homebrew)

(Type `ruby --version` to check whether Ruby is available on your system)

```console
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

* Check whether **Homebrew** has been installed correctly
```console
$ brew doctor
```

You should then see - **Your system is ready to brew!** on your terminal screen

* Update **Homebrew** and its formulae
```console
$ brew update
```

#### Git

* Install [git](https://git-scm.com/) (Using Homebrew)
```console
$ brew install git
```

* ...and check if **git** has been correctly installed.
```console
$ git --version
```
You should then see the version information **only**.

#### Fetching the repository via `git`

* Clone the repository using git.
```console
$ git clone https://github.com/achillesrasquinha/Practical-Deep-Learning.git
```
This just goes ahead and pulls the source files from the remote git repository.

* Ensure you're pointing to the repository's root directory
```console
$ cd Practical-Deep-Learning
```

#### Dependency Requirements for both, Development and Production

* Install Python 3 (Using Homebrew) <br/> (Comes with [`pip`](https://pip.pypa.io) - Python's Package Manager installed)
```console
$ brew install python3
```

##### Installing Python dependencies
###### Creating a Python Virtual Environment
<p align="justify">
We recommend you to install the repository's Python Dependencies within a <a href="https://virtualenv.pypa.io"><code>virtualenv</code></a> (A <code>virtualenv</code> goes ahead and creates an isolated Python environment for you).
</p>

* Install and Create a `virtualenv` named **venv**
```console
$ pip3 install virtualenv         # Installs a Python Virtual Environment
$ virtualenv .venv/py3 -p python3 # Creates  a Python Virtual Environment named `py3`
$ source .venv/py3/bin/activate   # Goes ahead and activates the Virtual Environment for you.
```

* Now, simply install Python Dependencies
##### For Production only
```console
(py3) $ pip install -r requirements.txt
```

##### For Development only
```console
(py3) $ pip install -r requirements-dev.txt
```

#### Dependency Requirements for Development
<p align="justify">
<a href="https://github.com/achillesrasquinha/candis.git">candis</a> comes with out-of-the-box precompiled JavaScript and CSS files. However if you're interested in building one yourself, you'd then require <a href="https://nodejs.org">Node.js</a> and <a href="http://sass-lang.com">SASS</a> as additional dependencies.
</p>

* Install Node.js (Using Homebrew) <br/> (Comes with `npm` - Node's Package Manager installed).
```console
$ brew install node
```

* Install SASS (as a Ruby Gem)
```console
$ gem install sass
```

### Tried and Tested
<p align="justify">
<b>NOTE:</b> If you're attempting to revise this page after successfully installing, kindly add the required details in the following format only.
</p>

| Name         | Version | By
|--------------|---------|---
| macOS Sierra | 10.12.5 | Achilles Rasquinha <br/> [@achillesrasquinha](https://github.com/achillesrasquinha), achillesrasquinha@gmail.com