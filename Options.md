What each option of the web of the server does. The same manual is in the **Manual** page of the web, also without logging in.

## How it works

Services say where they are, and whoever needs one asks for it. The calls between them do not go through the server.

### 1. Services register

![Two instances of Orders register in the discovery server](images/1-services-register.svg)

Each running copy of a service is an **instance**. It registers again every few seconds, so the server knows it is alive.

### 2. A caller asks

![A caller asks the discovery server for Orders and receives an address](images/2-a-caller-asks.svg)

`FindService` returns all the instances, and `GetService` only one, chosen by the [load balancing](Options#load-balancing).

### 3. It calls the service

![The caller calls Orders directly, not through the discovery server](images/3-it-calls-the-service.svg)

If the server stops, the callers keep using the instances they already know.

## Services

The [Services](Options#services) page shows every instance and lets you act on them.

### Enabled

![Orders B is switched off and the server only hands out Orders A](images/enabled.svg)

Initial value: `on`

Switch an instance off to stop handing it out, for example before maintenance. The service keeps running, and who already has its address can still call it.

### Clear offline

![The offline instances disappear from the list and the healthy ones stay](images/clear-offline.svg)

Removes from the list the instances that are offline. If one comes back, it registers again by itself.

### Health filter

![The four states of an instance: starting, healthy, unhealthy and offline](images/health-filter.svg)

Initial value: `All`

Shows only the instances in one state. Each service reports its own health, and only the healthy ones are handed out.

### Connection problems

![A firewall stops Web from reaching Orders B, so it uses Orders A and tells the server](images/connection-problems.svg)

Appears when a registered service cannot connect to another one. That caller uses other instances meanwhile. Check the network and the firewalls between them.

## Access

The api key is for the services, in [gRPC settings](Options). The login is for the people, in [web settings](Options#access).

### Require an api key

![A service with the key registers, and another without it is rejected](images/require-an-api-key.svg)

**Generate a key** creates a strong one and shows it only once. **Save my key** uses the one you type. Put it in `ClientConfigurationOptions.ApiKey` of every service: the ones with the previous key stop registering at once.

### Stop requiring a key

![Without an api key any machine can register](images/stop-requiring-a-key.svg)

Any machine that reaches the gRPC port can register and search. Only for tests or isolated networks.

### Web login

![A person with user and password sees the web, and another without them only the login page](images/web-login.svg)

Initial value: `asked the first time`

One user and password for the web. The first visit asks to create it, or to continue without login. Changing them closes the other open sessions. **Remove the login** leaves the web visible to everybody. The manual of the web is always public.

### Unlock code

![Without login, changes are allowed from the server machine or with the code of the log](images/unlock-code.svg)

Without a web login, only the server machine can make changes. From another one, type the code written in the server log. It changes on every start and lasts one hour in your browser.

## Registration times

The life of an instance, from its last registration until it disappears from the list.

### Refresh time

![A service registers every three seconds](images/refresh-time.svg)

Initial value: `3 seconds`

How often each service registers again. Shorter means fresher data and more traffic.

### Time out

![Ten seconds after the last registration the instance becomes offline](images/time-out.svg)

Initial value: `10 seconds`

Without news for this long, the instance is offline and is not handed out. Use at least three times the refresh time, so one lost message does not matter.

### Remove offline after

![One hour after the last registration an offline instance is removed from the list](images/remove-offline-after.svg)

Initial value: `3600 seconds`

Keeps the list clean. With `0` they stay until somebody clears them. Disabled instances are always kept, so they are still disabled when they come back.

## Auto discovery

Lets the services find the server without writing its address in each one.

### Announce the server

![The server announces itself to all the services of the network](images/announce-the-server.svg)

Initial value: `on`

Services with an empty `DiscoveryServerHost` wait for the announcement. It only reaches the local network and does not work from inside Docker: write the address of the server there.

### Multicast group

![Only the services that listen to the same group receive the announcement](images/multicast-group.svg)

Initial value: `224.0.0.100`

The address of the announcements, like the channel of a radio. From 224.0.0.0 to 239.255.255.255, and the same in the services (`AutoDiscoverMulticastGroup`).

### Multicast port

![The announcement enters through the same port in the server and the service](images/multicast-port.svg)

Initial value: `5478`

The same in the services (`AutoDiscoverPort`). It is UDP: open it in the firewall of their machines.

### Every

![The server announces itself every five seconds, and a service that starts in between waits for the next one](images/every.svg)

Initial value: `5 seconds`

Time between announcements. A service that starts waits for the next one, at most this long.

## Load balancing

Which instance `GetService` returns when there are several. Only the enabled and healthy ones take part. The numbers on the arrows are the order of the calls.

### Round robin

![Example of calls shared with Round robin](images/round-robin.svg)

Initial value: `selected`

Each instance in turn. Simple and predictable, good when the instances are alike.

### Weighted round robin

![Example of calls shared with Weighted round robin](images/weighted-round-robin.svg)

In turn, giving each instance a share proportional to its Weight (client option). For machines of different power.

### Random

![Example of calls shared with Random](images/random.svg)

A random instance, more likely the higher its Weight.

### Least connections

![Example of calls shared with Least connections](images/least-connections.svg)

The instance with the fewest requests in progress for its Weight. Services report them with TrackRequest; without it, the fewest handed out since the last report.

### Power of two choices

![Example of calls shared with Power of two choices](images/power-of-two-choices.svg)

Two random instances, keeping the one with fewer requests in progress. Avoids every caller rushing to the same instance with data a few seconds old.

### Least response time

![Example of calls shared with Least response time](images/least-response-time.svg)

The fastest instance, taking into account its requests in progress. Services report it with TrackRequest.

### Resource based (CPU)

![Example of calls shared with Resource based (CPU)](images/resource-based-cpu.svg)

Random, more likely the more free CPU an instance has. Uses the Cpu of SystemInfoMetadataProvider.

### Consistent hash (sticky)

![Example of calls shared with Consistent hash (sticky)](images/consistent-hash-sticky.svg)

The same key always gets the same instance (sessions, caches). The key is sent by the caller, or its IP address.

### Principal (active - passive)

![Example of calls shared with Principal (active - passive)](images/principal-active-passive.svg)

Always the principal instance, the others only when there is no principal.

### Per service

![Orders uses the default strategy and Stock has its own](images/per-service.svg)

Initial value: `Default`

Gives a service its own strategy. The others keep the default one. The service appears here after it registers.

## Ports, TLS and certificate

These are read when the server starts: restart it after saving.

### gRPC port

![Services connect to port 6000 and browsers to another one](images/grpc-port.svg)

Initial value: `6000`

Where the services connect (`ClientConfigurationOptions.Port`). If you change it, change it in all of them. It does not open in a browser.

### Web HTTPS port

![The browser opens the web encrypted by port 5295](images/web-https-port.svg)

Initial value: `5295`

Encrypted address of the web. It uses the certificate below. `0` disables it, and then the passwords travel in clear text.

### Web HTTP port

![Port 5294 sends the browser to the https port](images/web-http-port.svg)

Initial value: `5294`

Without encryption. While HTTPS is enabled it only sends the browser there.

### Encrypt gRPC with TLS

![With TLS a spy on the network sees nothing, and without it the spy reads the data and the key](images/encrypt-grpc-with-tls.svg)

Initial value: `on if there is a certificate in the first start`

Protects the registrations and the api key. The services must use the same value in `UseSecureConnection` and trust the certificate.

### Certificate: Windows store

![The server takes the certificate from the Windows certificate store](images/certificate-windows-store.svg)

Initial value: `selected`

For Windows servers. The certificate is installed in the Personal store of the server user or of the machine, with its private key. If there is none, the server uses one created by itself: it is enough to start, but browsers show a warning and the services reject it.

### Certificate name or thumbprint

![The name selects one certificate among the ones of the store](images/certificate-name-or-thumbprint.svg)

Initial value: `dilan.ServiceDiscovery`

Which certificate of the store to use. The name should be the one the services use to reach the server. With several of the same name, write the thumbprint, which is unique.

### Certificate: a pfx file

![The server reads the certificate from a pfx file](images/certificate-a-pfx-file.svg)

For Linux, Docker, or when you prefer a file. **Upload a pfx** sends it from your machine and keeps it in the server, with the settings. It contains the certificate and its private key: keep it out of the source code.

### Path of the pfx

![A relative path starts at the application folder and a full path can be anywhere in the server](images/path-of-the-pfx.svg)

Initial value: `dilan.serviceDiscovery.pfx`

Only if the file is already in the server. A path of the server machine, not of yours. The user that runs the server must be able to read the file.

### Password of the pfx

![The password opens the pfx file to take the private key](images/password-of-the-pfx.svg)

The one written when the file was created. If you do not change the file, leave it empty to keep the current one.

### Restore configuration values

![The values saved from the web are discarded and the ones of the configuration files are used again](images/restore-configuration-values.svg)

Forgets the ports and certificate saved from the web, and goes back to the ones of the configuration files. It appears when there is something saved.

## More options

There are more, only for the configuration files and for the services, in the [README](https://github.com/dilandau2001/Dilan.ServiceDiscovery#readme).
