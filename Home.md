Service discovery for .NET, based on gRPC. Services register in a server, and whoever needs one asks for it. It works with
.NET Framework 4.8 and with modern .NET.

![Two instances of Orders register in the discovery server](images/1-services-register.svg)

## Contents

- **[How to start](How-to-start)**: the code of the client for each use case, and the settings it expects in the web.
- **[Options](Options)**: what each option of the web does, with a picture.
- **[Create a service discovery client with Autofac](Create-a-service-discovery-client-with-Autofac)**: registering the client in the container.

## The server

Download it from the [releases](https://github.com/dilandau2001/Dilan.ServiceDiscovery/releases), or run it with Docker following
the [step by step guide](https://github.com/dilandau2001/Dilan.ServiceDiscovery/blob/master/HowToDocker.md). It needs the ASP.NET Core 10 runtime.
The first time, the web asks you to create the user. The rest is configured there, also the [certificate](Options#ports-tls-and-certificate).

| Address | For |
|---|---|
| `https://localhost:5295` | The web: services, settings and manual |
| Port `6000` | gRPC, where the services connect |

## The library

```powershell
dotnet add package Dilan.GrpcServiceDiscovery.Grpc
```

## More information

- [Documentation](https://github.com/dilandau2001/Dilan.ServiceDiscovery#readme): load balancing, failures, metrics and production checklist.
- [Changelog](https://github.com/dilandau2001/Dilan.ServiceDiscovery/blob/master/CHANGELOG.md)
