This wiki is an attempt to provide a set of in-depth guides on how to use the various components provided by this library.

View the [Changelog](https://github.com/localshred/protobuf/blob/master/CHANGES.md) or [Release Notes](https://github.com/localshred/protobuf/releases) to get info on what is changing between versions.

-----

### Past & Future
* [API Changelog](https://github.com/localshred/protobuf/releases) - What's changed from version to version?
* [API Roadmap](https://github.com/localshred/protobuf/wiki/API-Roadmap) - Future hopes and dreams.
* [Contributing Guide](https://github.com/localshred/protobuf/blob/master/CONTRIBUTING.md) - For tips on how to get your issue/code resolved more quickly (hint: use the correct base branch).

### General Usage & API
* [Installation](https://github.com/localshred/protobuf/wiki/Installation) - Get up and running.
* [Compiling with `protoc`](https://github.com/localshred/protobuf/wiki/Compiling-Definitions) - Compile your `.proto` files to ruby.
* [Compiling with `rake`](https://github.com/localshred/protobuf/wiki/Compiling-Definitions#wiki-compiling-with-rake) - Subsection describing how to compile with our built-in rake tasks.
* [Messages & Enums](https://github.com/localshred/protobuf/wiki/Messages-&-Enums) - Working with messages and enums.
* [Serialization](https://github.com/localshred/protobuf/wiki/Serialization) - Convert your protos to/from bytes.
* [Environment Variables](https://github.com/localshred/protobuf/wiki/Environment-Variables) - List of env vars and their purposes.

### RPC Services & Servers
* [Services](https://github.com/localshred/protobuf/wiki/Services) - Handling requests from clients.
* [Service Filters](https://github.com/localshred/protobuf/wiki/Service-Filters) - Think Rails controller filters. Neat.
* [Servers](https://github.com/localshred/protobuf/wiki/Servers) - Servers route requests to services from clients.
* _Configuring a Socket Server_ - Using socket transport in your rpc server.
* _Configuring a ZMQ Server_ - Using zmq transport in your rpc server.
* [ServiceDirectory & Dynamic Discovery](https://github.com/localshred/protobuf/wiki/Dynamic-Discovery) - Configuring a cluster of servers and clients to talk to each other with next to "zero config".

### RPC Clients
* [Sending RPC Requests](https://github.com/localshred/protobuf/wiki/Clients) - Calling services from client processes with AJAX-like DSL.
* [RPC with ActiveRemote](https://github.com/liveh2o/active_remote) - Client requests with an ActiveRecord-like DSL.