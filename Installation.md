If you wish to compile `.proto` definitions to ruby, you will need to install [Google's Protocol Buffers](http://code.google.com/p/protobuf) from your favorite package manager or from source. This gem currently supports protobuf up to 3.6.x.

_**Note:** the compiled headers are not a runtime requirement for this library to work, they are only necessary if you wish to compile your definitions to ruby._

### OSX Install

```shell
$ brew install protobuf
```

### Ubuntu
```shell
$ sudo apt-get install -y protobuf
```

### Gem Install

Once the protobuf package is installed, install this gem with RubyGems or Bundler.

```shell
$ gem install protobuf
```

* * *

Next: [Compiling Definitions](https://github.com/localshred/protobuf/wiki/Compiling-Definitions)  
Back: [API Roadmap](https://github.com/localshred/protobuf/wiki/API-Roadmap)