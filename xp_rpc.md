# Overview

xp_rpc is a plugin that allows high performance RPC communication between an NWN2 server and any set of microservices. A microservice can be built in any supported language of both [gRPC](https://grpc.io/) and [Protocol Buffers](https://developers.google.com/protocol-buffers/).

# How Does It Work

The core system uses a handful of protobuf messages and services to build a data contract between the service and the NWN2 server. A microservice can then be developed in any supported language and define the service implementations for each NWNX endpoints. A YAML configuration will be manually set with the list of the service names and their respective paths. With the NWNX4 application running and the xp_rpc plugin installed, the plugin is ready to transmit requests to the microservice.

All that will be left is to send requests through the module.

`NWScript
NWNXSetString("RPC", "TestService", "foo", 0, "bar");
`