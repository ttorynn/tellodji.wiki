# Overview

There is a few quirks with this library I would like to point out before the documentation begins:
- Kwargs are nicknamed "preferences" everywhere for a more semantic meaning
- This library is synchronous by default, but can be asynchronous with the use of threads and callbacks. It does not however implement Futures for asyncio. I may change this in the future

Each section contains context for how the methods within that section operate and common denominators across all of them. This allows for less repetition.

Each function and class also has its own respective docstrings that will show up in your IDE, this documentation will reuse a lot of those docstrings.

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
- ips?: The IP addresses you would like the Tello sockets to bind & connect to. There must be at least 1 IP address with others inputted as None.
First one is for the command and state servers, second one is for the video server (ipv4/ipv6, Defaults to 192.168.10.1, 0.0.0.0)
- ports?: The ports you would like the Tello sockets to bind & connect to. There must be at least 2 ports with others inputted as None.
First one is for the command server, second one is for the state server, third one is for the video server (Defaults to 8889, 8890, 11111)

### Preferences
- debug?: Enable/Disable the debug mode for verbose console logging (Defaults to False/Disabled)
- default_distance?: The default distance you would like the drone to move if none is provided during a movement function (Defaults to 50cm)
- default_rotation?: The default degrees you would like the drone to rotate if none is provided during a movement function (Defaults to 90deg, must be between 1 - 360deg)
- default_speed?: The default speed you would like the drone to move at (Defaults to 30cm/s, must be between 10 - 60cm/s)
- mission_pad?: Enable/Disable the detection of mission pads (Defaults to False/Disabled)
- safety?: Enable/Disable automatically landing the drone if an error is raised within the class while it's flying (Defaults to True/Enabled)
- sync?: Make library as synchronous by default. Meaning if no callback value is provided to certain methods, it will default to None instead of False. If a function is provided for this preference, it will be set to the default callback for every method. Does not include video methods (Defaults to True/Enabled)
- syncfix?: Enable/Disable preventing commands going out of sync, if an asynchronous method hasn't completed when a synchronous method is called it will wait for the asynchronous task to complete (Defaults to True/Enabled)
- timeout?: The amount of time you would like to wait for a response from a drone before a timeout error is raised. If 0 is provided it will have no timeout (Defaults to 7s)
- takeoff?: Enable/Disable automatically making the drone takeoff on class construction. Unchangeable after construction (Defaults to False/Disabled)
- video?: Enable/Disable video on by default. Will send the streamon command to the drone. Unchangeable after construction (Defaults to False/Disabled)

### Constants
- M1-8: Mission pad values used for methods that require a mission pad as a parameter
- HD: Resolution value that represents the 1280 x 720 (720p) for methods that have a resolution parameter
- SD: Resolution value that represents the 852 x 480 (480p) for methods that have a resolution parameter

# Properties

Properties are the attributes within the Tello class (e.g. default rotation, ips, etc...). They have 2 methods each, a setter and a getter. These methods are pretty self explanatory, one returns the current value of that attribute/property (getter), the other one sets it (setter). Setters will throw an error if the value provided to them is the same as the currently set one, and also will temporarily stop all command and state activity if you set the ports or ip in the middle of your script.

## Context

Every getter method takes 0 parameters and only returns the currently set value.
Every setter methods takes 1 parameter (the value you would like that attribute to be set to) and sets it, returning None.
Any setter that accepts None as a value means it will autofill in the currently set values for you, but at least 1 or more actual value must be provided

## Methods

### Tello.ips

The IP addresses you would like the Tello sockets to bind & connect to. There must be at least 1 IP address with others inputted as None.
First one is for the command and state servers, second one is for the video server (ipv4/ipv6)

**Getter**

Returns the current IP addresses the Tello socket's are sending to/receiving from

```py
Tello.ips() -> tuple[str]
```

**Setter**

Changes the Tello socket's IP addresses to the ones provided. Does not change the ip of any method ran beforehand

```py
Tello.set_ips(ips: tuple[str | None]) -> None
```

Parameters
- ip: The IP's that that you want the sockets to switch to (ipv4/ipv6)

### Tello.ports

The ports you would like the Tello sockets to bind & connect to. There must be at least 2 ports with others inputted as None.
First one is for the command server, second one is for the state server, third one is for the video server

**Getter**

Returns the current ports the Tello socket's are sending to/receiving from

```py
Tello.ports() -> tuple[int]
```

**Setter**

Changes the Tello socket's ports to the ones provided. Does not change the ports of any method ran beforehand

```py
Tello.set_ports(ports: tuple[int | None]) -> None
```

Parameters
- ports: The ports that that you want the sockets to switch to

### Tello.Debug

Debug mode for verbose console logging

**Getter**

Returns the state the debug preference is set to

```py
Tello.debug() -> bool
```

**Setter**

Enables/Disables the debug mode for verbose console logging

```py
Tello.set_debug(preference: bool) -> None
```

Parameters
- preference: The state to set the debug preference to (True/False)


### Tello.default_distance

The default distance you would like the drone to move if none is provided during a movement function

**Getter**

Returns the current set default distance you want the drone to go

```py
Tello.default_distance() -> int
```

**Setter**

Changes the default distance the drone will move if none is provided during a movement function

```py
Tello.set_default_distance(distance: int) -> None
```

Parameters
- distance: The distance you want the drone to move (20+ cm)


### Tello.default_rotation

The default degrees you would like the drone to rotate if none is provided during a movement function

**Getter**

Returns the current set default rotation you want the drone to rotate

```py
Tello.default_rotation() -> int
```

**Setter**

Changes the default degrees the drone will rotate if none is provided during a movement function

```py
Tello.set_default_rotation(rotation: int) -> None
```

Parameters
- rotation: The distance you want the drone to turn (1 - 360deg)

### Tello.default_speed

The current set default speed you want the drone to go

**Getter**

Returns the current set default speed you want the drone to go

```py
Tello.default_speed() -> int
```

**Setter**

Changes the default speed the drone will move if none is provided during a movement function that requires one or
when doing a movement function that doesn't have a speed input. This setter is blocking

```py
Tello.set_default_distance(distance: int) -> None
```
*Note: The reason this setter is blocking is because it synchronously sends the 'speed' command to the drone which sets the default speed on the drone itself for commands that dont have a speed input*

Parameters
- speed: The speed you want the drone to move at (10 - 60cm/s)

### Tello.mission_pad

Detect Tello mission pads the drone

**Getter**

Returns the state the mission pad preference is set to

```py
Tello.mission_pad() -> bool
```

**Setter**

Enables/Disables the use of the drones mission pad detection. When enabled forward and downward mission pad detection is enabled. This setter is blocking

```py
Tello.set_mission_pad(preference: bool) -> None
```
*Note: The reason this setter is blocking is because it synchronously sends the 'mon' or 'moff' commands to the drone which sets the detection on the drone itself*

Parameters
- preference: The state to set the mission pad preference to (True/False)

### Tello.safety

Automatically land the drone if an error is raised within the class while it's flying

**Getter**

Returns the state the safety preference is set to

```py
Tello.safety() -> bool
```

**Setter**

Enables/Disables landing the drone if an error is raised within the class and the drone is flying

```py
Tello.set_safety(preference: bool) -> None
```

Parameters
- preference: The state to set the safety preference to (True/False)

### Tello.sync

Make library as synchronous by default. Meaning if no callback value is provided to certain methods, it will default to None instead of False. If a function is provided for this preference, it will be set to the default callback for every method. Does not include video methods

**Getter**

Returns the state the sync preference is set to

```py
Tello.sync() -> bool
```

**Setter**

Enables/Disables the library as synchronous by default. Meaning if no callback value is provided to certain methods, it will default to None instead of False.
If a function is provided for this preference, it will be set to the default callback for every method. Does not include video methods

```py
Tello.set_sync(preference: bool | Callable) -> None
```

Parameters
- preference: The state to set the sync preference to (True/False)

### Tello.syncfix

Prevents commands going out of sync, if an asynchronous method hasn't completed when a synchronous method is called it will wait for the asynchronous task to complete

**Getter**

Returns the state the syncfix preference is set to

```py
Tello.syncfix() -> bool
```

**Setter**

Enables/Disables preventing commands going out of sync, if an asynchronous method hasnt completed when a synchronous method is called it will wait for the asynchronous task to complete

```py
Tello.set_syncfix(preference: bool) -> None
```

Parameters
- preference: The state to set the syncfix preference to (True/False)


### Tello.timeout

The current amount of time the Tello socket's wait before raising an error

**Getter**

Returns the current amount of time the Tello socket's wait before raising an error

```py
Tello.timeout() -> int
```

**Setter**

Changes the Tello socket's timeout to the one provided. Does not change the timeout of any method ran beforehand

```py
Tello.set_timeout(timeout: int) -> None
```

Parameters
- timeout: The amount of time you would like the socket's to wait for a response from a drone before a timeout error is raised (Must be at least 1 second)

# Movement Methods

These methods send movement commands to the drone. Some require mission pads to be enabled and most require the drone to be flying beforehand. You can either use the [Tello.takeoff()](#tellotakeoff) method or set the takeoff preference in the constructor to True.
 
## Context

All these methods accept a 'callback' preference. If set to...
- False: The method is synchronous/blocking. Returns the response from the drone (str)
- None: The method is asynchronous but does not have a callback. Although if syncfix is enabled then it will wait for the asynchronous queue to finish before running any synchronous Tello method called afterwards
- Callable: Aka a function, this serves as a callback function which will be called after a response is received from the drone with said response as the first argument provided (str)

If a method is run as asynchronous it will return the class for method chaining:

```py
# Example where the drone takes off, goes forward the default distance, and lands
Tello.takeoff(None).forward(None).land(None)
```

Otherwise it will return the response from the drone as stated above (str)

In the docstrings the callbacks are defined as so:

```
A function to be called once a response from the drone is received with said response as 
the first argument in string form. If a none value is provided, this method will be 
non-blocking but will have no callback. If false is provided, this method will be blocking
and return the response (Defaults to false/blocking)
```

## Methods

### Tello.takeoff

Makes the drone automatically takeoff to a height of 80cm
*Note: The 80cm height is defined by the SDK and is unchangeable to my knowledge*

```py
Tello.takeoff(**preferences) -> Union['Tello', str]
```

Preferences
- callback?: [Read the context for this section](#context-1)

### Tello.land

Makes the drone automatically land at it's current position

```py
Tello.land(**preferences) -> Union['Tello', str]
```

Preferences
- callback?: [Read the context for this section](#context-1)

### Tello.emergency

Stops all drone motors immediately in case of emergency

```py
Tello.emergency(**preferences) -> Union['Tello', str]
```

Preferences
- callback?: [Read the context for this section](#context-1)

# Question methods

## Context

## Methods

# State methods

## Context

## Methods

# Photo/Video methods

## Context

## Methods
