## Requirements
To use Jekyll, you need Ruby with version 2.2.5 or higher installed. Check your Ruby version or follow the instruction below to get installed.
```
$ ruby --version
ruby 2.X.X
```

## Install on Ubuntu
```
$ sudo apt install ruby ruby-dev build-essential
```

## Install on Windows
Go to https://rubyinstaller.org/ download and run the installer.

## Clone the repository
Make sure you have Git installed.
```
$ sudo apt install git
$ git clone https://github.com/SiG-FSTM/sig-fstm.github.io.git
$ cd sig-fstm.github.io
```
## Install Bundler
The recommend way to manage ruby gems is using [Bundler](http://bundler.io/). Bundler manages Ruby gem dependencies, reduces Jekyll build errors, and prevents environment-related bugs. To install Bundler, you must install Ruby.
```
$ gem install bundler
```
## Install Jekyll
In this repository there's a file `Gemfile` which is use to track Jekyll install dependencies. Start install them by issuing the following command:
```
$ bundle install
```
After done install Jekyll and dependencies, run Jekyll on your localhost by issuing the following command:
```
$ bundle exec jekyll serve
```
The sig-fstm.github.io website are now running on your localhost. Open your browser and go to https://127.0.0.1:4000