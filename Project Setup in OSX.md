In order to start developing verboice, there are a few prerequisites to install before you can successfully run `bundle install`

-  You need to have installed the latest version of the xcode developer tools:
```
xcode-select --install
```

- You need an specific version of ZeroMQ from homebrew:
```
brew tap homebrew/versions
brew install zeromq22
bundle config --global build.zmq "--with-zmq-dir=/usr/local/Cellar/zeromq22/2.2.0 --with-zmq-lib=/usr/local/Cellar/zeromq22/2.2.0/lib/"
```

-  You should have installed libyaml:
```
brew install libyaml
```

- In order to run the project, after the bundle is complete, you need to instal SOX:
```
brew install sox
```