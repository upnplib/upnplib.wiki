## UPnP™ Device Architecture 1.1
For general reference the [UPnP™ Device Architecture 1.1](https://www.upnp.org/specs/arch/UPnP-arch-DeviceArchitecture-v1.1.pdf) with Document Revision Date: October 15, 2008 is used.

## Overview of the **UPnP™** steps
Program Modules and API calls assigned to the individual steps of the **UPnP™** Device Architecture as far as possible.

### Step 0: Addressing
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
### Step 1: Discovery
Managed with **SSDP**, the Simple Service Discovery Protocol.
### Step 2: Description
### Step 3: Control
Managed with **SOAP**, the Simple Object Access Protocol.
### Step 4: Eventing
Managed with **GENA**, the General Event Notification Architecture.
### Step 5: Presentation

## Typical usage
Overview of typical usage of the UPnPlib as practiced with the [sample programs](https://github.com/upnplib/upnplib/tree/main/sample). As far as possible default settings are used. That is mainly using the IPv4 protocol stack.
- UpnpInit2()<br/>
The library must be initialized with calling this function. Nothing will work before. it should be finished with calling UpnpFinish().
- UpnpSetWebServerRootDir()<br/>
The internal webserver needs a directory in the local file structure where it find its static html and xml files for communication with the outside world. This directory will it use as the root-directory for its documents. With calling `UpnpSetWebServerRootDir()` you will specify it. The sample program has some simple web files located at `${UPNPLIB_PROJECT_SOURCE_DIR}/sample/web`. If you set this the internal webserver will use `/` to access files and subdirectories in `${UPNPLIB_PROJECT_SOURCE_DIR}/sample/web`, e.g. `/tvdevicedesc.xml`. The Variable `${UPNPLIB_PROJECT_SOURCE_DIR}` can be given with `CMake`. Otherwise you have to specify the full path to the web directory.
- UpnpRegisterRootDevice*()<br/>
UpnpRegisterClient()<br/>
The **UPnP™** architecture knows devices and control points. Devices act as server, control points as clients. A single physical device may include multiple logical devices. Multiple logical devices can be modeled as a single root device with embedded logical devices or as multiple root devices (perhaps with no embedded devices). A device application cannot make any other API calls until it registers using this function. It returns a device handle that identifies the root device for further operation with the library. Applications can also register as control points with `UpnpRegisterClient()` that returns a client handle.

## To be thread-safe
Because it isn't possible in general to test if a software is thread-safe I will ensure this by using recognized methods:
- [Using data that is not shared between threads](https://softwareengineering.stackexchange.com/a/285942)
- Using immutable data
- [Message passing with threads](https://web.mit.edu/6.005/www/fa14/classes/20-queues-locks/message-passing/#message_passing_with_threads)
