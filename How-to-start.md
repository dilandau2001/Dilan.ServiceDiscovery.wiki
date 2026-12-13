The code of the client for each case, and the settings it expects in the web of the server. The samples need version 1.0.4 or newer.

- [1. Prepare](#1-prepare)
- [2. Register a service](#2-register-a-service)
- [3. Call a service](#3-call-a-service)
- [ASP.NET Core or a worker](#aspnet-core-or-a-worker)
- [A Windows service with .NET Framework](#a-windows-service-with-net-framework)
- [Without writing the server address](#without-writing-the-server-address)
- [Production: encrypted and with a key](#production-encrypted-and-with-a-key)
- [Share the load](#share-the-load)
- [The same user, always the same instance](#the-same-user-always-the-same-instance)
- [One working and the others waiting](#one-working-and-the-others-waiting)
- [Separate environments](#separate-environments)
- [Health and your own data](#health-and-your-own-data)

## 1. Prepare

Add the library to your service. It works with .NET Framework 4.8 and with modern .NET. Use the version of the server or a newer one.

The samples need `using Dilan.GrpcServiceDiscovery.Grpc;`. They start without encryption, to see it work first. Then go to [Production](How-to-start#production-encrypted-and-with-a-key).

![Two instances of Orders register in the discovery server](images/1-services-register.svg)

```powershell
dotnet add package Dilan.GrpcServiceDiscovery.Grpc
```

| In the web | Value |
|---|---|
| [gRPC port](Options#grpc-port) | 6000 |
| [Encrypt gRPC with TLS](Options#encrypt-grpc-with-tls) | off, only for the first tests |
| [Api key](Options#require-an-api-key) | not required, only for the first tests |

## 2. Register a service

The service says its name and the port where it listens. The client registers again every few seconds, and reconnects by itself if the server stops.

`ServiceAddress` is the address given to the callers. By default, the one of this machine. Set it yourself in containers or with several network cards.

```csharp
var client = new ServiceDiscoveryClient(
    new ConsoleLogger<ServiceDiscoveryClient>(),
    new ClientConfigurationOptions
    {
        DiscoveryServerHost = "localhost", // machine of the discovery server
        Port = 6000,
        UseSecureConnection = false,       // must match the server
        ServiceName = "Orders",
        CallbackPort = 7001                // port where Orders listens
    },
    new MulticastClient(new ConsoleLogger<MulticastClient>()),
    new[] { new SystemInfoMetadataProvider() });

await client.Start(); // from now on it registers by itself

Console.WriteLine("Press Enter to stop");
Console.ReadLine();

await client.Stop();  // nobody receives this instance anymore
```

| In the web | Value |
|---|---|
| [Refresh time](Options#refresh-time) | 3 seconds |
| [Time out](Options#time-out) | 10 seconds |

**You should see:** Orders in the Services page, with a Healthy badge. After pressing Enter it changes to Offline at once.

## 3. Call a service

The caller uses a client like the one of the previous step, with its own name. Create only one for the whole application.

Only connection errors are tried again. Any other error is yours, because the service may have attended the request.

![The caller calls Orders directly, not through the discovery server](images/3-it-calls-the-service.svg)

```csharp
var http = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };

// Asks for an instance, calls it and, if it cannot connect, tries another
string orders = await client.CallService("Orders", service =>
    http.GetStringAsync($"http://{service.ServiceHost}:{service.ServicePort}/orders"));

// Or only ask, and make the call your way
GetServiceResponse one = await client.GetService("Orders");
FindServiceResponse all = await client.FindService("Orders");
```

| In the web | Value |
|---|---|
| [Default strategy](Options#load-balancing) | Round robin |

**You should see:** The Picked column of the Services page grows in each instance.

## ASP.NET Core or a worker

The client lives in the dependency container, so any class can receive `ServiceDiscoveryClient` in its constructor to call other services.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton(new ClientConfigurationOptions
{
    DiscoveryServerHost = "localhost",
    UseSecureConnection = false,
    ServiceName = "Orders",
    CallbackPort = 7001
});
builder.Services.AddSingleton<IMulticastClient, MulticastClient>();
builder.Services.AddSingleton<IMetadataProvider, SystemInfoMetadataProvider>();
builder.Services.AddSingleton<ServiceDiscoveryClient>();
builder.Services.AddHostedService<DiscoveryRegistration>();

var app = builder.Build();
app.MapGet("/orders", () => "the orders");
app.Run("http://*:7001");

// Registers when the application starts and says goodbye when it stops
public sealed class DiscoveryRegistration(ServiceDiscoveryClient client) : IHostedService
{
    public Task StartAsync(CancellationToken cancellationToken) => client.Start();

    public Task StopAsync(CancellationToken cancellationToken) => client.Stop();
}
```

| In the web | Value |
|---|---|
| [Encrypt gRPC with TLS](Options#encrypt-grpc-with-tls) | the same as UseSecureConnection |

**You should see:** Orders, Healthy, while the application runs. Offline at once when it closes.

## A Windows service with .NET Framework

The same library and the same code. Nothing from ASP.NET Core is needed. It also uses `System.ServiceProcess` and `System.Threading.Tasks`.

```csharp
public class OrdersService : ServiceBase
{
    private readonly ServiceDiscoveryClient _client = new ServiceDiscoveryClient(
        new ConsoleLogger<ServiceDiscoveryClient>(),
        new ClientConfigurationOptions
        {
            DiscoveryServerHost = "localhost",
            UseSecureConnection = false,
            ServiceName = "Orders",
            CallbackPort = 7001
        },
        new MulticastClient(new ConsoleLogger<MulticastClient>()),
        new IMetadataProvider[] { new SystemInfoMetadataProvider() });

    protected override void OnStart(string[] args)
    {
        // Without waiting: Windows expects a quick answer
        Task.Run(() => _client.Start());
    }

    protected override void OnStop()
    {
        // Says goodbye to the server and frees everything
        _client.Dispose();
    }
}
```

| In the web | Value |
|---|---|
| [Encrypt gRPC with TLS](Options#encrypt-grpc-with-tls) | the same as UseSecureConnection |

**You should see:** Orders, Healthy, when the Windows service starts.

## Without writing the server address

For services in the same local network as the server. It does not work through routers, nor with the server in Docker.

![The server announces itself to all the services of the network](images/announce-the-server.svg)

```csharp
var options = new ClientConfigurationOptions
{
    DiscoveryServerHost = "",                    // empty: wait for the announcement
    AutoDiscoverMulticastGroup = "224.0.0.100",  // the same as the server
    AutoDiscoverPort = 5478,                     // the same as the server
    UseSecureConnection = false,
    ServiceName = "Orders",
    CallbackPort = 7001
};
```

| In the web | Value |
|---|---|
| [Announce the server](Options#announce-the-server) | on |
| [Multicast group](Options#multicast-group) | 224.0.0.100 |
| [Multicast port](Options#multicast-port) | 5478, open for UDP in the firewall |

**You should see:** The service appears a few seconds after starting, when it hears the announcement.

## Production: encrypted and with a key

Order: first the certificate, then TLS, restart the server, and last the key. Keep the key out of the source code.

If the certificate is self-signed, install it as trusted in the machines of the clients instead of accepting any certificate.

![With TLS a spy on the network sees nothing, and without it the spy reads the data and the key](images/encrypt-grpc-with-tls.svg)

```csharp
var options = new ClientConfigurationOptions
{
    DiscoveryServerHost = "discovery.mycompany.com", // a name that the certificate includes
    UseSecureConnection = true,
    AllowInvalidCertificates = false,                // true only for tests
    ApiKey = Environment.GetEnvironmentVariable("DISCOVERY_API_KEY") ?? "",
    ServiceName = "Orders",
    CallbackPort = 7001
};
```

| In the web | Value |
|---|---|
| [Certificate](Options#ports-tls-and-certificate) | one with the name of the server |
| [Encrypt gRPC with TLS](Options#encrypt-grpc-with-tls) | on |
| [Api key](Options#require-an-api-key) | Generate a key, and copy it to the services |
| [Web login](Options#web-login) | a user and a password |

**You should see:** The service Healthy. With a wrong key it does not appear, and the log of the client says why.

## Share the load

Choose the strategy in the web. The callers do not change.

- **Weighted round robin**: machines of different power. Needs `Weight`.
- **Least connections**, **Power of two choices** and **Least response time**: requests of different duration. Need `TrackRequest`.
- **Resource based**: calculations. Needs `SystemInfoMetadataProvider`.

See all of them in [Load balancing](Options#load-balancing).

```csharp
var options = new ClientConfigurationOptions
{
    DiscoveryServerHost = "localhost",
    UseSecureConnection = false,
    ServiceName = "Orders",
    CallbackPort = 7001,
    Weight = 3 // this machine can do three times the work of one with 1
};

// In the service, around each request it attends.
// The server then knows how busy and how fast this instance is
using (client.TrackRequest())
{
    await AttendRequest();
}
```

| In the web | Value |
|---|---|
| [Load balancing, per service](Options#per-service) | Orders: the one you need |

**You should see:** Weight, ActiveRequests and ResponseTimeMs in the metadata of each instance.

## The same user, always the same instance

For services that keep sessions or caches in memory. Without a key, the address of the caller is used.

```csharp
// The same key always gets the same instance while it is available
var mine = await client.GetService("Carts", key: userId);

var cart = await client.CallService("Carts", service =>
    http.GetStringAsync($"http://{service.ServiceHost}:{service.ServicePort}/carts/{userId}"), key: userId);
```

| In the web | Value |
|---|---|
| [Load balancing, per service](Options#per-service) | Carts: Consistent hash (sticky) |

**You should see:** For the same user, the same instance. It only changes if that one stops.

## One working and the others waiting

For work that only one instance can do at a time. The server names one principal for each service and scope, and another when it stops or is disabled.

If the principal loses the network, the server names another after the time out, so for that long two could believe they are active. Check often, and protect the data that cannot be written twice.

```csharp
// In the service: work only while this instance is the principal.
// Without an answer of the server it is not sure, so it waits
var found = await client.FindService("Billing");

var active = found.Ok && !found.FromCache && found.Services.Any(n =>
    n.Principal &&
    n.ServiceHost == client.Options.ServiceAddress &&
    n.ServicePort == client.Options.CallbackPort);

if (active)
{
    await DoTheWork();
}
```

| In the web | Value |
|---|---|
| [Load balancing, per service](Options#per-service) | Billing: Principal (active - passive) |
| [Time out](Options#time-out) | short, the others wait this long to take over |

**You should see:** One instance with the Principal tag. If you stop it, another one takes the tag.

## Separate environments

One server for several environments, customers or places. A search with a scope finds the scopes that contain that text, so avoid names like `test` and `test2`.

It separates, it does not protect: any client with the key can search in any scope.

```csharp
var options = new ClientConfigurationOptions
{
    DiscoveryServerHost = "localhost",
    UseSecureConnection = false,
    ServiceName = "Orders",
    CallbackPort = 7001,
    Scope = "production"
};

// Only the instances of that scope
var orders = await client.GetService("Orders", "production");
```

| In the web | Value |
|---|---|
| [Nothing to change](Options#services) | scopes are created by the clients |

**You should see:** The scope of each instance in the Services page.

## Health and your own data

An instance that is not healthy stays in the list, but nobody receives it until it is healthy again. To take one out by hand, switch off **Enabled** in the Services page.

![The four states of an instance: starting, healthy, unhealthy and offline](images/health-filter.svg)

```csharp
// Sent to the server in the next registration
client.ServiceHealth = databaseWorks
    ? EnumServiceHealth.Healthy
    : EnumServiceHealth.Unhealthy;

// Your own data, visible in the Services page
client.ExtraData["version"] = "2.4.1";
```

| In the web | Value |
|---|---|
| [Enabled](Options#enabled) | on |

**You should see:** The badge of the instance changes in the next registration. Your data, in its metadata.
