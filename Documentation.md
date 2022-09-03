# Overview

There is a few quirks with this library I would like to point out before the documentation begins:

-   Kwargs are nicknamed "preferences" everywhere for a more semantic meaning
-   This library is synchronous by default, but can be asynchronous with the use of threads and callbacks. It does not however implement Futures for asyncio. I may change this in the future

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
Tello(ips: tuple[Union[str, None], Union[str, None]] = ('192.168.10.1', '0.0.0.0'), ports: tuple[Union[int, None], Union[int, None], Union[int, None]] = (8889, 8890, 11111), **preferences: Union[int, bool]) -> None
```

### Parameters

-   ips?: The IP addresses you would like the Tello sockets to bind & connect to. There must be at least 1 IP address with others inputted as None.
    First one is for the command and state servers, second one is for the video server (ipv4/ipv6, Defaults to 192.168.10.1, 0.0.0.0)
-   ports?: The ports you would like the Tello sockets to bind & connect to. There must be at least 2 ports with others inputted as None.
    First one is for the command server, second one is for the state server, third one is for the video server (Defaults to 8889, 8890, 11111)

### Preferences

-   debug?: Enable/Disable the debug mode for verbose console logging (Defaults to False/Disabled)
-   default_distance?: The default distance you would like the drone to move if none is provided during a movement function (Defaults to 50cm)
-   default_rotation?: The default degrees you would like the drone to rotate if none is provided during a movement function (Defaults to 90deg, must be between 1 - 360deg)
-   default_speed?: The default speed you would like the drone to move at (Defaults to 30cm/s, must be between 10 - 60cm/s)
-   mission_pad?: Enable/Disable the detection of mission pads (Defaults to False/Disabled)
-   safety?: Enable/Disable automatically landing the drone if an error is raised within the class while it's flying (Defaults to True/Enabled)
-   sync?: Make library as synchronous by default. Meaning if no callback value is provided to certain methods, it will default to None instead of False. If a function is provided for this preference, it will be set to the default callback for every method. Does not include video methods (Defaults to True/Enabled)
-   syncfix?: Enable/Disable preventing commands going out of sync, if an asynchronous method hasn't completed when a synchronous method is called it will wait for the asynchronous task to complete (Defaults to True/Enabled)
-   timeout?: The amount of time you would like to wait for a response from a drone before a timeout error is raised. If 0 is provided it will have no timeout (Defaults to 7s)
-   takeoff?: Enable/Disable automatically making the drone takeoff on class construction. Unchangeable after construction (Defaults to False/Disabled)
-   video?: Enable/Disable video on by default. Will send the streamon command to the drone. Unchangeable after construction (Defaults to False/Disabled)

### Constants

-   M1-8: Mission pad values used for methods that require a mission pad as a parameter
-   HD: Resolution value that represents the 1280 x 720 (720p) for methods that have a resolution parameter
-   SD: Resolution value that represents the 852 x 480 (480p) for methods that have a resolution parameter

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
Tello.ips() -> tuple[str, str]
```

**Setter**

Changes the Tello socket's IP addresses to the ones provided. Does not change the ip of any method ran beforehand

```py
Tello.set_ips(ips: tuple[str | None]) -> None
```

Parameters

-   ip: The IP's that that you want the sockets to switch to (ipv4/ipv6)

### Tello.ports

The ports you would like the Tello sockets to bind & connect to. There must be at least 2 ports with others inputted as None.
First one is for the command server, second one is for the state server, third one is for the video server

**Getter**

Returns the current ports the Tello socket's are sending to/receiving from

```py
Tello.ports() -> tuple[int, int, int]
```

**Setter**

Changes the Tello socket's ports to the ones provided. Does not change the ports of any method ran beforehand

```py
Tello.set_ports(self, ports: tuple[Union[int, None], Union[int, None], Union[int, None]]) -> None
```

Parameters

-   ports: The ports that that you want the sockets to switch to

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

-   preference: The state to set the debug preference to (True/False)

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

-   distance: The distance you want the drone to move (20+ cm)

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

-   rotation: The distance you want the drone to turn (1 - 360deg)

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

_Note: The reason this setter is blocking is because it synchronously sends the 'speed' command to the drone which sets the default speed on the drone itself for commands that dont have a speed input_

Parameters

-   speed: The speed you want the drone to move at (10 - 60cm/s)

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

_Note: The reason this setter is blocking is because it synchronously sends the 'mon' or 'moff' commands to the drone which sets the detection on the drone itself_

Parameters

-   preference: The state to set the mission pad preference to (True/False)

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

-   preference: The state to set the safety preference to (True/False)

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

-   preference: The state to set the sync preference to (True/False)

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

-   preference: The state to set the syncfix preference to (True/False)

### Tello.timeout

The current amount of time the Tello socket's wait before raising an error

**Getter**

Returns the current amount of time the Tello socket's wait before raising an error

```py
Tello.timeout() -> Union[int, None]
```

**Setter**

Changes the Tello socket's timeout to the one provided. Does not change the timeout of any method ran beforehand

```py
Tello.set_timeout(timeout: int) -> None
```

Parameters

-   timeout: The amount of time you would like the socket's to wait for a response from a drone before a timeout error is raised (Must be at least 1 second)

# Command Methods

These methods send commands to the drone. Some require mission pads to be enabled and most require the drone to be flying beforehand. You can either use the [Tello.takeoff()](#tellotakeoff) method or set the takeoff preference in the constructor to True.

## Context

All these methods accept a 'callback' preference. If set to...

-   False: The method is synchronous/blocking. Returns the response from the drone (str)
-   None: The method is asynchronous but does not have a callback. Although if syncfix is enabled then it will wait for the asynchronous queue to finish before running any synchronous Tello method called afterwards
-   Callable: Aka a function, this serves as a callback function which will be called after a response is received from the drone with said response as the first argument provided (str)

For some methods prefixed with 'get\_' that are in this section, they only accept False or a Callable since their return value is needed for them to provide any use.

If a method is run as asynchronous it will return the class for method chaining:

```py
# Example where the drone takes off, goes forward the default distance, and lands
Tello.takeoff(None).forward(None).land(None)
```

Otherwise it will return the response from the drone as stated above (str)

In the docstrings the callbacks are defined as so:

```
A function to be called once a response from the drone is received with said response as
the first argument in string form. If a None Value is provided, this method will be
non-blocking but will have no callback. If false is provided, this method will be blocking and
will return None (Defaults to False/blocking)
```

Remember it only defaults to False when not previously set by [Tello.set_sync()](#tellosync)

## Methods

### Tello.takeoff

Makes the drone automatically takeoff to a height of 80cm
_Note: The 80cm height is defined by the SDK and is unchangeable to my knowledge_

```py
Tello.takeoff(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.land

Makes the drone automatically land at it's current position

```py
Tello.land(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.emergency

Stops all drone motors immediately in case of emergency

```py
Tello.emergency(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.stop

Makes the drone hover in the air at it's current position

```py
Tello.stop(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.up

Makes the drone move up the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.up(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.down

Makes the drone move down the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.down(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.left

Makes the drone move left the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.left(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.right

Makes the drone move right the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.right(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.forward

Makes the drone move forward the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.forward(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.backward

Makes the drone move backward the provided amount of centimeters. If distance isn't provided, the default amount of distance set will be used

```py
Tello.backward(distance: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   distance?: Distance in centimeters you would like the drone to move (Defaults to None/default distance)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.clockwise

Makes the drone rotate clockwise the provided amount of degrees. If degrees isn't provided, the default amount of rotation set will be used

```py
Tello.clockwise(degrees: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   degrees?: Degrees you would like the drone to turn (Defaults to None/default rotation)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.counter_clockwise

Makes the drone rotate counter-clockwise the provided amount of degrees. If degrees isn't provided, the default amount of rotation set will be used

```py
Tello.counter_clockwise(degrees: int = None, **preferences) -> Union[None, 'Tello']:
```

Parameters

-   degrees?: Degrees you would like the drone to turn (Defaults to None/default rotation)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.flip_left

Makes the drone flip towards the left

```py
Tello.flip_left(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.flip_right

Makes the drone flip towards the right

```py
Tello.flip_left(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.flip_forward

Makes the drone flip forwards

```py
Tello.flip_left(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.flip_backward

Makes the drone flip backwards

```py
Tello.flip_left(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.go

Makes the drone go to the provided coordinates based of it's current position (0, 0, 0). If speed isn't provided, the default amount of speed set will be used

```py
Tello.go(x: int, y: int, z: int, speed: int = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   x: The x coordinate you would like the drone to go to (-500 - 500)
-   y: The y coordinate you would like the drone to go to (-500 - 500)
-   z: The z coordinate you would like the drone to go to (-500 - 500)
-   speed?: The speed you would like the drone to fly inbetween 10 - 100cm/s (Defaults to None/default speed)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.curve

Makes the drone fly in a curve according to the two provided coordinates based off it's current position (0, 0, 0). If speed isn't provided, the default amount of speed set will be used

```py
Tello.curve(x1: int, y1: int, z1: int, x2: int, y2: int, z2: int, speed: int = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   x1: The x coordinate you would like the drone to curve from (-500 - 500)
-   y1: The y coordinate you would like the drone to curve from (-500 - 500)
-   z1: The z coordinate you would like the drone to curve from (-500 - 500)
-   x2: The x coordinate you would like the drone to curve to (-500 - 500)
-   y2: The y coordinate you would like the drone to curve to (-500 - 500)
-   z2: The z coordinate you would like the drone to curve to (-500 - 500)
-   speed?: The speed you would like the drone to fly inbetween 10 - 60cm/s (Defaults to None/default speed)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.go_mid

Makes the drone go to the provided coordinates based off the provided mission pad. If speed isn't provided, the default amount of speed set will be used

```py
Tello.go_mid(x: int, y: int, z: int, mid: str, speed: int = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   x: The x coordinate you would like the drone to go to (-500 - 500)
-   y: The y coordinate you would like the drone to go to (-500 - 500)
-   z: The z coordinate you would like the drone to go to (-500 - 500)
-   mid: The mission pad ID you would like to base the coordinates off (m1 - m8)
-   speed?: The speed you would like the drone to fly inbetween 10 - 100cm/s (Defaults to None/default speed)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.curve_mid

Makes the drone fly in a curve according to the two provided coordinates based off the provided mission pad. If speed isn't provided, the default amount of speed set will be used

```py
Tello.curve_mid(x1: int, y1: int, z1: int, x2: int, y2: int, z2: int, mid: str, speed: int = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   x1: The x coordinate you would like the drone to curve from (-500 - 500)
-   y1: The y coordinate you would like the drone to curve from (-500 - 500)
-   z1: The z coordinate you would like the drone to curve from (-500 - 500)
-   x2: The x coordinate you would like the drone to curve to (-500 - 500)
-   y2: The y coordinate you would like the drone to curve to (-500 - 500)
-   z2: The z coordinate you would like the drone to curve to (-500 - 500)
-   mid: The mission pad ID you would like to base the coordinates off (m1 - m8)
-   speed?: The speed you would like the drone to fly inbetween 10 - 60cm/s (Defaults to None/default speed)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.jump

Makes the drone go to the provided coordinates based off the first provided mission pad then rotate to the yaw value based off the z coordinate of the second mission pad. If speed isn't provided, the default amount of speed set will be used

```py
Tello.jump(x: int, y: int, z: int, mid1: str, mid2: str, yaw: int, speed: int = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   x: The x coordinate you would like the drone to go to (-500 - 500)
-   y: The y coordinate you would like the drone to go to (-500 - 500)
-   z: The z coordinate you would like the drone to go to (-500 - 500)
-   mid1: The mission pad ID you would like to base the coordinates off (m1 - m8)
-   mid2: The mission pad ID you would like the drone to base the z coordinate off (m1 - m8)
-   yaw: The yaw you would like the drone to rotate to (1 - 360deg)
-   speed?: The speed you would like the drone to fly inbetween 10 - 100cm/s (Defaults to None/default speed)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.remote_controller

Moves the drone based off of simulating a remote controller. Each value provided is how far it will move from it's current position in that direction

```py
Tello.remote_controller(lr: int, fb: int, ud: int, y: int, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   lr: The left/right position (in cm)
-   fb: the forward/backward position (in cm)
-   ud: The up/down position (in cm)
-   y: The yaw (in deg)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.set_wifi

Sets the drones wifi SSID and password. Has a basic security check requiring 2 lowercase and 2 uppercase letters with 1 number. If no values are provided a terminal prompt will be used to collect them instead

```py
Tello.set_wifi(ssid: str = None, pwd: str = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   ssid?: The WiFi SSID you would like the drone to broadcast
-   pwd?: The password you would like the drone WiFi to be secure with

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.mission_pad_direction

Sets the drones mission pad detection. Requires mission pad detection to be enabled

```py
Tello.mission_pad_direction(dir: int, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   dir: The direction(s) you would like the drone to detect a mission pad with (0 = Downward only, 1 = Forward only, 2 = Downward and Forward)

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.connect_wifi

Turns the drone into station mode and connects to a new access point with the provided SSID and password. If no values are provided a terminal prompt will be used to collect them instead

```py
Tello.connect_wifi(ssid: str = None, pwd: str = None, **preferences) -> Union[None, 'Tello']
```

Parameters:

-   ssid?: The access point SSID you would like the drone to connect to
-   pwd?: The password for the access point you would like the drone to connect to

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_speed

Returns the current speed of the drone (in cm/s)

```py
Tello.get_speed(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_battery

Returns the current battery percentage of the drone

```py
Tello.get_speed(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_time

Returns the current flight time of the drone

```py
Tello.get_time(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_signal_noise

Returns the drones current WiFi SNR (signal:noise ratio)

```py
Tello.get_signal_noise(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_sdk

Returns the current Tello SDK version of the drone

```py
Tello.get_sdk(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.get_serial

Returns the serial number of the drone

```py
Tello.get_serial(**preferences) -> Union[None, 'Tello']
```

Preferences

-   callback?: [Read the context for this section](#context-1)

### Tello.stream

Enables/Disables the drones video stream

```py
Tello.get_serial(**preferences) -> Union[None, 'Tello']
```

Parameters

-   on?: The state to set the video stream to (Defaults to true/enabled)

Preferences

-   callback?: [Read the context for this section](#context-1)

# State methods

These methods grab values from a constantly updated state dictionary stored and updated when the drone sends it through the state channel

## Context

All these methods are non blocking and do not take in any parameters. Some of these states require mission pads to be enabled and connected, if the state isn't found it will raise an error saying mission pads are required.

Even though some values could possibly be parsed into an integer, some come with special characters within them so if needed you can parse them using `int()` yourself.

## Methods

### Tello.get_mission_pad

Returns the current mission pad ID of the one detected or None if not detected

```py
Tello.get_mission_pad() -> Union[str, None]
```

### Tello.get_mpxyz

Returns the current x, y, and z coordinates of the current detected mission pad or None if not detected

```py
Tello.get_mpxyz() -> Union[tuple[str], None]
```

### Tello.get_mpx

Returns the current x coordinate of the current detected mission pad or None if not detected

```py
Tello.get_mpx() -> Union[str, None]
```

### Tello.get_mpy

Returns the current y coordinate of the current detected mission pad or None if not detected

```py
Tello.get_mpy() -> Union[str, None]
```

### Tello.get_mpz

Returns the current z coordinate of the current detected mission pad or None if not detected

```py
Tello.get_mpz() -> Union[str, None]
```

### Tello.get_pry

Returns the current pitch, roll, and yaw of the drone (in degrees)

```py
Tello.get_pry() -> tuple[str]
```

### Tello.get_pitch

Returns the current pitch of the drone (in degrees)

```py
Tello.get_pitch() -> str
```

### Tello.get_roll

Returns the current roll of the drone (in degrees)

```py
Tello.get_roll() -> str
```

### Tello.get_yaw

Returns the current yaw of the drone (in degrees)

```py
Tello.get_yaw() -> str
```

### Tello.get_xyzspd

Returns the current speed on the x, y, and z axis of the drone (in cm/s)

```py
Tello.get_xyzspd() -> tuple[str]
```

### Tello.get_xspd

Returns the current speed on the x axis of the drone (in cm/s)

```py
Tello.get_xpsd() -> str
```

### Tello.get_yspd

Returns the current speed on the y axis of the drone (in cm/s)

```py
Tello.get_ypsd() -> str
```

### Tello.get_zspd

Returns the current speed on the z axis of the drone (in cm/s)

```py
Tello.get_zpsd() -> str
```

### Tello.get_temps

Returns the highest and lowest temperature the drone has experienced (in celsius)

```py
Tello.get_temps() -> tuple[str]
```

### Tello.lowest_temp

Returns the lowest temprature the drone has experienced (in celsius)

```py
Tello.lowest_temp() -> str
```

### Tello.highest_temp

Returns the highest temprature the drone has experienced (in celsius)

```py
Tello.highest_temp() -> str
```

### Tello.fllight_length

Returns the distance the drone has flown in total (in cm)

```py
Tello.flight_length() -> str
```

### Tello.get_height

Returns the current height of the drone (in cm)

```py
Tello.get_height() -> str
```

### Tello.get_pressure

Returns the current air pressure of the drone (in cm)

```py
Tello.get_pressure() -> str
```

### Tello.get_time

Returns the total amount of time the drone motors have been used for

```py
Tello.get_time() -> str
```

### Tello.get_axyz

Returns the current acceleration on the x, y, and z axis of the drone (in cm/s)

```py
Tello.get_axyz() -> tuple[str]
```

### Tello.get_ax

Returns the current acceleration on the x axis of the drone (in cm/s)

```py
Tello.get_ax() -> str
```

### Tello.get_ay

Returns the current acceleration on the y axis of the drone (in cm/s)

```py
Tello.get_ay() -> str
```

### Tello.get_az

Returns the current acceleration on the z axis of the drone (in cm/s)

```py
Tello.get_az() -> str
```

# Photo/Video methods

These methods are used for recording video with the drone, taking photos, and live streaming to a browser

## Context

All these methods have varying callback functionality generally following the same structure as explained in the [context section for command methods](#context-1). They will be listed for each method since there is only a few methods and some have very much different functionality.

Methods that accept a resolution can be used with the class constants:

-   Tello.HD
-   Tello.SD

For easy semantic access to qualities. Tello drones record video in the 3:4 aspect ratio.

All methods that accept a path can be used to define the file as well. But if you are just specifying a path with no specific filename, it must have a terminating slash:

-   /path/to/dir/ ✅
-   /path/to/dir ❌

Otherwise, you can also specify a filename and format if you wish. These must be together otherwise it will assume you provided a directory without a terminating slash:

-   /path/to/dir/file.extension ✅
-   /path/to/dir/file ❌

## Methods

### Tello.photo

Takes a photo using the provided/default preferences. If no path is provided, it automatically creates a photos folder in the current directory with the photo having the current timestamp as the name and in png format @ 1280 x 720 (720p) resolution

```py
Tello.photo(**preferences) -> Union[None, 'Tello']
```

Preferences

-   path?: A string path that can also include provided file name and format. For pure directories, it must have a trailing forward slash (Defaults to ./photos/TIMESTAMP.png)
-   resolution?: A tuple of the resolution you would like the photo to be in. Goes up to 960 x 720 (Defaults to HD/720p)
-   window?: Enable/Disable a preview window after the photo is taken (Defaults to False/disabled)
-   callback?: A function to be called once the image proccesing for the photo is complete with the absolute path of said photo as the first argument. If a None Value is provided, this method will be non-blocking but will have no callback. If False is provided, this method will be blocking and return the response (Defaults to False/blocking)

### Tello.photo_bytes

Returns the bytes of the photo taken in the provided/default resolution

```py
Tello.photo_bytes(**preferences) -> Union[bytes, 'Tello']
```

Preferences

-   resolution?: A tuple of the resolution you would like the photo to be in. Goes up to 1280 x 720 (Defaults to HD/720p)
-   callback?: A function to be called once the image proccesing for the photo is complete with the bytes of said photo as the first argument. If False is provided, this method will be blocking and return the response. Does not accept None since the return value of this function is needed (Defaults to False/blocking)

### Tello.start_video

Takes a video using the provided/default parameters. If no path is provided, it automatically creates a videos folder in the current directory with the video having the current timestamp as the name and in mp4 format @ 1280 x 720 (720p) resolution and in 60fps. Will not stop recording until the [Tello.stop_video()](#tellostop_video) method is run

```py
Tello.start_video(**preferences) -> None
```

Preferences

-   path?: A string path that can also include provided file name and format. For pure directories, it must have a trailing forward slash (Defaults to ./videos/TIMESTAMP.mp4)
-   resolution?: A tuple of the resolution you would like the video to be in. Goes up to 1280 x 720 (Defaults to HD/720p)
-   framerate?: An integer of the framerate you would like the video to be in. Goes up to 60fps (Defaults to 60fps)
-   window?: Enable/Disable a live preview window while the video is being taken. If enabled a web folder will be created for the livestream and will be deleted at the end (Defaults to false/disabled)
-   callback?: A function to be called once the [Tello.stop_video()](#tellostop_video) method is called with the absolute path to said video as the first argument. Does not accept False since the video recorder always runs in a seperate thread (Defaults to None)

### Tello.video_bytes

Returns a list of each video frame with the bytes of said frame being taken in the provided/default resolution. Will not stop appending frames until the provided max frames is met or the [Tello.stop_frames()](#tellostop_frames) method is run

```py
Tello.video_bytes(**preferences) -> Union[list[bytes], 'Tello']
```

Preferences

-   resolution?: A tuple of the resolution you would like the video to be in. Goes up to 1280 x 720 (Defaults to HD/720p)
-   frames?: The max amount of frames you would like to be generated (Defaults to 0/unlimited)
-   callback?: A function to be called once the max amount of frames is reached or the [Tello.stop_frames()](#tellostop_frames) method is run with the bytes of said video frames as the first argument. If False is provided, this method will be blocking and return the response. Does not accept None since the return value of this function is needed (Defaults to False/blocking)

### Tello.live

Displays a live feed of the drone video inside a browser window in the provided/default resolution and framerate. Will not shut down the webserver until the [Tello.stop_live()](#tellostop_live) method is run

```py
Tello.live(**preferences) -> None
```

Preferences

-   resolution?: A tuple of the resolution you would like the video to be in. Goes up to 1280 x 720 (Defaults to HD/720p)
-   framerate?: An integer of the framerate you would like the video to be in. Goes up to 60fps (Defaults to 60fps)

### Tello.stop_video

Ends the [Tello.start_video()](#tellostart_video) method from recording data. The resulting video will be saved to disk and if the window preference was enabled the webserver will be shutdown

```py
Tello.stop_video() -> None
```

### Tello.stop_frames

Stops the [Tello.video_bytes()](#tellovideo_bytes) method from collecting frames

```py
Tello.stop_frames() -> None
```

### Tello.stop_live

Shuts down the live() method webserver

```py
Tello.stop_live() -> None
```

# Exiting

The last method is to exit the class and stop all currently running threads. After this method is run, no methods for this class will work and it will automatically deleted by the garbage collector.

Exits the class and closes all threads. If the drone is still flying, it will be landed if the safety preference is enabled

```py
exit(wait: bool = True) -> None
```

Parameters

-   wait?: Enable/Disable waiting for the asynchronous queue to finish (Defaults to True/Enabled)

Congrats, you've reached the end of the document!
