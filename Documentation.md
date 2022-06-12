# Overview

There is a few quirks with this library I would like to point out before the documentation begins:
- Kwargs are nicknamed "preferences" everywhere for a more semantic meaning
- This library is synchronous by default, but can be asynchronous with the use of threads and callbacks. It does not however implement Futures for asyncio. I may change this in the future

Each section contains context for how the methods within that section operate and common denominators across all of them. This allows for less repetition.

If you are looking to Quickstart or are new to python in general, I recommended checking out the [Introduction](https://github.com/zahtec/tellodji/wiki/Introduction) portion of this wiki

# Constructor

The main class for the Tello library. Used to construct a socket that will send & receive data from any
Tello Ryze drone. If an IP address or any ports were provided they will be used in the construction of the sockets.
Made for the v2.0 and v1.3 of the Tello Ryze SDK. For anything video related, ffmpeg must be installed.
Kwargs are nicknamed preferences for semantic reasons

## Usage

```py
Tello(ips: tuple[int | None] = ('192.168.10.1', '0.0.0.0'), ports: tuple[int | None] = (8889, 8890, 11111), **preferences) -> None
```

### Parameters
- ips?: The IP addresses you would like the Tello sockets to bind & connect to. There must be at least 1 IP address with others inputted as None. First one is for the command and state servers, second one is for the optional video server (ipv4/ipv6, Defaults to 192.168.10.1, 0.0.0.0)
- ports?: The ports you would like the Tello sockets to bind & connect to. There must be at least 2 ports with others inputted as None. First one is for the command server, second one is for the state server, third one is for the optional video server (Defaults to 8889, 8890, 11111)

### Preferences
- default_distance?: The default distance you would like the drone to move if none is provided during a movement function (Defaults to 50cm)
- default_rotation?: The default degrees you would like the drone to rotate if none is provided during a movement function (Defaults to 90deg, must be between 1 - 360deg)
- default_speed?: The default speed you would like the drone to move at (Defaults to 30cm/s, must be between 10 - 60cm/s)
- timeout?: The amount of time you would like to wait for a response from a drone before a timeout error is raised. If 0 is provided it will have no timeout (Defaults to 7s)
- sync?: Make library as synchronous by default. Meaning if no callback value is provided to certain methods, it will default to none instead of false. If a function is provided for this preference, it will be set to the default callback for each method. Does not include video methods (Defaults to true/enabled)
- safety?: Enable/Disable landing the drone if an error is raised (Defaults to true/enabled)
- takeoff?: Enable/Disable automatically making the drone takeoff on class contrusction (Defaults to false/disabled))
- syncfix?: Enable/Disable preventing commands going out of sync, if an asynchronous method hasnt completed when a synchronous method is called it will wait for the asynchronous task to complete (Defaults to true/enabled)
- mission_pad?: Enable/Disable the detection of mission pads (Defaults to false/disabled)
- video?: Enable/Disable video on by default. Will send the streamon command to the drone (Defaults to false/disabled)
- debug?: Enable/Disable the debug mode for verbose console logging (Defaults to false/disabled)

### Constants
- M1-8: Mission pad values used for methods that require a mission pad as a parameter
- HD: Resolution value that represents the 1280 x 720 (720p) for methods that have a resolution parameter
- SD: Resolution value that represents the 852 x 480 (480p) for methods that have a resolution parameter

# Properties

Properties are the attributes within the Tello class (e.g. default rotation, ips, etc...). They have 2 methods each, a setter and a getter. These methods are pretty self explanatory, one returns the current value of that attribute (getter), the other one sets it (setter). Setters will throw an error if the value provided to them is the same as the currently set one, and also will temporarily stop all command and state activity if you set the ports or ip in the middle of your script.

## Context

Every getter method takes 0 parameters and only returns the currently set value.
Every setter methods takes 1 parameter (the value you would like that attribute to be set to) and sets it, returning None.

## Methods

### Ips

The current IP addresses the Tello socket's are sending to/receiving from

**Getter**

Returns the current IP addresses the Tello socket's are sending to/receiving from

```py
Tello.ips() -> tuple[str]
```

**Setter**

Changes the Tello socket's IP address to the one provided. Does not change the ip of any method ran beforehand

```py
Tello.set_ips(ips: tuple[str]) -> None
```

Parameters
- ip: The IP that that you want the sockets to switch to (ipv4/ipv6)

# Movement Methods

## Context

## Methods

# Question methods

## Context

## Methods

# State methods

## Context

## Methods

# Photo/Video methods

## Context

## Methods
