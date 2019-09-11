Notes on setting up an environment for developing on both the mobile app and the backend (might split to separate pages later).

These notes are written for Ubuntu 18.04, though may add some asides for development on Windows which I have also done (using Cygwin, though Node.js native, since Node.js hasn't been packaged for Cygwin).  But unless otherwise stated this is on an Ubuntu 18.04 system.

As usual, start by cloning this repository:

    $ git clone git@github.com:RenewalResearch/Renewal.git

# Mobile app

The mobile app is developed using [React Native](https://facebook.github.io/react-native/) and [Expo](https://expo.io/), the rapid-iteration build/development toolchain built around React Native. Expo also provides its own APIs for smoothing out platform differences that aren't handled, for some reason, by the React Native core.  Hence it's necessary to first have a working Node.js installation and to install Expo.

## Node.js installation

Following [these instructions](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/development_environment) (we will not be creating a sample Express project, though you can if you want to learn how; I just used these instructions because they provided a nice summary of how to get started:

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

# Development with Docker

TODO