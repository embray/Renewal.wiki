Notes on setting up an environment for developing on both the mobile app and the backend (might split to separate pages later).

These notes are written for Ubuntu 18.04, though may add some asides for development on Windows which I have also done (using Cygwin, though Node.js native, since Node.js hasn't been packaged for Cygwin).  But unless otherwise stated this is on an Ubuntu 18.04 system.

As usual, start by cloning this repository:

    $ git clone git@github.com:RenewalResearch/Renewal.git

# Mobile app

The mobile app is developed using [React Native](https://facebook.github.io/react-native/) and [Expo](https://expo.io/), the rapid-iteration build/development toolchain built around React Native. Expo also provides its own APIs for smoothing out platform differences that aren't handled, for some reason, by the React Native core.  Hence it's necessary to first have a working Node.js installation and to install Expo.

## Node.js installation

Following [these instructions](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/development_environment) (we will not be creating a sample Express project, though you can if you want to learn how; I just used these instructions because they provided a nice summary of how to get started:

    $ sudo apt install curl  # In case you don't already have curl
    $ curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
    $ sudo apt install -y nodejs

And for a basic test:

    $ node -v
    v10.16.3
    $ npm -v
    6.9.0

By default, installing packages "globally" with `npm install -g` will actually try to install packages quite globally on your system, under `/usr/lib/node_modules`.  This is not ideal because then we'd need to `sudo` any time we want to globally install packages with npm.  Instead we'll set npm to install under our own private `~/.local`:

    $ mkdir -p ~/.local/bin
    $ npm config set prefix ~/.local

You can confirm the setting took in your local `~/.npmrc`:

    $ sed -n '/^prefix/p' ~/.npmrc
    prefix=/home/embray/.local/

(in my case).  If you don't already use `~/.local/bin` from some other context, make sure to add something to your `.profile` to add it to your `PATH`:

    $ cat <<_EOF_ >> ~/.profile
    
    if [ -d ~/.local/bin ]; then
        export PATH="~/.local/bin:\$PATH"
    fi
    _EOF_
    $ source ~/.profile
    $ echo $PATH
    ~/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin

## Expo installation and setup

The main `expo` package is listed as one of the dependencies of the mobile app itself (i.e. in its `package.json`).  So it will be installed when installing the app's other dependencies (which we'll get to).  But the command-line front-end for working with Expo is installed by the `expo-cli` package:

    $ npm install -g expo-cli
    $ expo -V
    3.0.10

On your phone install the Expo app from the app store.

It is useful to register a user account on Expo.  This step isn't strictly necessary but it speeds things up (no need to use QR codes to link your in-development app to the device--your project will instead show up automatically on the home page of the app if you're logged in on both ends, and have the development tools running on your local machine.

Once you have an Expo account you can log in on your development machine by running

    $ expo login

and providing your username and password.

## Getting started on mobile app development with Expo

Change directories into the Renewal repository (for now; the mobile app might be separated into a separate repository later), and then into the `mobileapp/` directory:

    $ cd mobileapp

Install all dependent node modules locally:

    $ npm install

This should download and extract all dependencies of the project into `./node_modules/`.  You will likely see a variety of ASCII art fly past in the process.

The app is already configured to use Expo, so there is no need to run `expo init` (you can see it's already been initialized with `app.json` which is a file output by Expo).

To start the Expo development server, run either `expo start` or `npm start` (the latter is set up as an alias for the former).  It should output something like:

    Starting project at /home/embray/src/Renewal/mobileapp
    Expo DevTools is running at http://localhost:19002
    Opening DevTools in the browser... (press shift-d to disable)
    Starting Metro Bundler on port 19001.
    Tunnel ready.

Then it will print out a big QR code.  Sometimes it takes a few seconds to reach this point especially for the first time.  If you have a default browser configured it will open the "Expo Development Tools" interface in the browser, typically at `http://localhost:19002/`.  Here you can see logs from the JavaScript build process, as well as select the connection type through which your local development machine will send updates to the Expo app on your phone.  You can use the Expo app to either scan the QR code or, if you created an Expo account and are logged in on both ends, then the project will just show up automatically and you can connect to it.  For some reason it tends to default to "LAN" for the connection type, but this will of course only work if both your development machine and your phone are connected to the same network, and the network's firewall rules allow it.  One easy way I've found to this is to enable Wi-Fi hotspot mode on your phone, and use your development machine to connect to the phone's Wi-Fi hotspot.  It means you'll be using the internet connection through your phone (unless you also have an ethernet connection), but I found this also works well for development with Expo.

If this doesn't work, you can change the connection type to "Tunnel", which sends the connection through the internet on Expo's servers.  This works well but *might* be a little slower.  It's worth experimenting which connection type works best for you.

Once you connect the Expo app to your project, the local development machine will begin building the JavaScript bundle.  Here you might get errors if there are syntax or missing dependency errors in the code, or anything else that can cause built-time errors.  Fix the errors and it should keep rebuilding continuously until it works.  Then it sends the JavaScript bundle over to the app and loads it.


# Backend

Make sure at a minimum the following packages are installed so that you can easily install the requirements from `requirements.txt` in a virtualenv.  It helps to install Numpy system-wide, as long as the system Numpy is recent enough (otherwise you may need to resort to using conda, or worse, building Numpy yourself).  This is also only an issue for local development; not running the app in a Docker container:

    $ sudo apt install python3 python3-dev python3-numpy virtualenvwrapper build-essential

I like to use virtualenvwrapper but this is optional.  After it's installed you can put something like

    source /usr/share/virtualenvwrapper/virtualenvwrapper.sh

in your `.profile` or `.bashrc`, or just run it manually.  This installs some shell functions for convenient management of virtualenvs.  Then make a virtualenv for the project like:

    $ mkvirtualenv -p /usr/bin/python3 --system-site-packages renewal

Again, we use `--system-site-packages` to use the system Numpy, at the very least, if possible.  If that doesn't work then there are other approaches (e.g. conda, as previously mentioned).  If successful it should automatically activate the new virtualenv (you should see `(renewal)` inserted at the beginning of your shell prompt).  Then run

    $ pip install -r requirements.txt

to install all the development requirements.  This also installs the local source package in editable mode (i.e. `pip install -e .`) which you can confirm by running:

    $ python -c 'import newssourceaggregator; print(newssourceaggregator.__path__[0])'

and it should print the path to your source tree.


# Development with Docker

Follow the [official instructions](https://docs.docker.com/v17.09/engine/installation/linux/docker-ce/ubuntu/#set-up-the-repository) for installing Docker on Ubuntu (or other Linuxes).  For Debian and Ubuntu the steps typically look like:

    $ sudo apt-get update
    $ sudo apt-get install -y \
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common
    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    $ sudo apt-key fingerprint 0EBFCD88  # Just to verify
    $ sudo add-apt-repository \
        "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
        $(lsb_release -cs) \
        stable"
    $ sudo apt-get update
    $ sudo apt-get install docker-ce

For convenience's sake you should also add yourself to the `docker` group so that you can work with the Docker daemon without using `sudo`:

    $ sudo adduser "$(whoami)" docker

Keep in mind you will need to start a new login session for the new group to take effect.

It will also be useful to install `docker-compose`, which unfortunately doesn't have up-to-date packages (don't be tempted to `apt install docker-compose`; you'll get a very old version):

    $ sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    $ sudo chmod +x /usr/local/bin/docker-compose