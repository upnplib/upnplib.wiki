I will use this Wiki to document general issues and collect references. At start it will have only some headwords and headers but it should get better and better.

## To be thread-safe
Because it isn't possible in general to test if a software is thread-safe I will ensure this by using recognized methods:
- [Using data that is not shared between threads](https://softwareengineering.stackexchange.com/a/285942)
- Using immutable data
- [Message passing with threads](https://web.mit.edu/6.005/www/fa14/classes/20-queues-locks/message-passing/#message_passing_with_threads)

## Typical usage
For an entry I will give an overview of typical usage of the UPnPlib as practiced with the [sample programs](https://github.com/upnplib/upnplib/tree/main/sample). I will try to order it to the sections given by the [UPnP™ Device Architecture 1.1](https://www.upnp.org/specs/arch/UPnP-arch-DeviceArchitecture-v1.1.pdf).

### 0 Addressing
#### Mainly used module
- miniserver
#### Typical used API calls
- UpnpInit2()
- UpnpFinish()
- UpnpGetServerIpAddress()
- UpnpGetServerPort()
- UpnpGetServerIp6Address()
- UpnpGetServerPort6()
- UpnpGetServerUlaGuaIp6Address()
- UpnpGetServerUlaGuaPort6()
- UpnpSetWebServerRootDir()
- UpnpRegisterRootDevice*()

### 1 Discovery
Managed with **SSDP**, the Simple Service Discovery Protocol.
### 2 Description
### 3 Control
Managed with **SOAP**, the Simple Object Access Protocol.
### 4 Eventing
Managed with **GENA**, the General Event Notification Architecture.
### 5 Presentation
