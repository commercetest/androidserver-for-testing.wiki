# Context
We want to be able to establish network communications between Android emulators.

Several steps are involved, including:
1. Creating Android Virtual Devices (AVDs) which become the Android devices when running in their respective emulators.
2. Starting the emulators and knowing their names (which tend to reflect the IP ports they run on - useful for telnet operations).
3. Configuring port forwarding between the host computer and the respective emulator.
4. Installing and running suitable network software in each of the emulators. For this codebase, use Android Studio or the command line gradle build command(s) to build the web server and then install it into each running emulator instance. Android Studio takes care of the many details and is the main tool I've used here as it's streamlined once you're familiar with using it.

For this codebase, the webserver is hard-coded to listen to, and respond to, requests made to TCP port 5000. The host computer (the one where the emulators are running) has an IP address of 10.0.2.2 assigned to it by Android. This is used by this codebase to make requests to another instance of the emulator on the same host computer.

The adb networks are configured for each emulator to map a source port on the host to port 5000 within the emulator this means that the web server can be accessed using `localhost` on the host computer or `10.0.2.2` from another emulator.

```
adb forward --list
emulator-5554 tcp:5000 tcp:5000
emulator-5556 tcp:6000 tcp:5000
```

# Testing the connectivity
Tests can be performed from the host computer to individual emulator instances. In the above example, requests to `localhost:5000` will be forwarded to `emulator-5554` and requests to `localhost:6000` to `emulator-5556`. 

Similarly within an emulator requests to `10.0.2.2:5000` will be forwarded to port `5000` on `emulator-5554` and requests to `10.0.2.2:6000` will be forwarded to port `6000` on `emulator-5556`.

## Using terminal commands to check the web server running in an emulator
`wget` is a useful command line utility to check a web server, including this one. Here's an example of using it to request and retrieve a small text file I've incorporated into the embedded web server:
```
 wget http://localhost:6000/assets/gnunetbanner.txt

```
This file can also be requested via your preferred web browser using the same http request. Note: the connections are not secured with `https:` the default protocol these days. Configuring SSL is unnecessary work for the testing we're doing locally for network connectivity.

## Checking IP ports
In linux and macOS `netstat -an | grep "LISTEN "` will show which ports are listening on the host computer. There are several ports used by Android's `adb` server and the respective emulator(s) which are included in this list. Key here is to check that port 5000 and port 6000 are both listed as LISTENing. 
