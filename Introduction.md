# Getting started

TelloDji is a super simple library for interfacing with the Tello drone SDK. It provides many features I will get into later, but for now let's start off with the basics.

## Installation

Firstly, let's install tellodji if you haven't already

**Using pip:**

```
pip install tellodji
```

Or, if you have multiple versions of python installed:

```
pip3 install tellodji
```

**Using git:**

```
git clone https://github.com/zahtec/tellodji.git
```

## Initial Setup

Now, let's import tellodji into the scope:

```py
import tellodji
```

And then we can construct our class using [tellodji.Tello()](https://github.com/zahtec/tellodji/wiki/Documentation#constructor):

```py
drone = tellodji.Tello(debug = True)
```

*Note: Here I use drone as my variable name and will continue to do so for the rest of this simple tutorial, but it is not required to be called this. I also set the debug parameter to True since it gives verbose console messages, but again this isn't required*

So now that we have our class constructed with the debug preference set to True. Now we can continue onto some basic movement commands that will maneuver our drone around!

## Taking off & Moving around

Let's start by making our drone takeoff, since most methods require the drone to be flying in order for them to execute.

```py
drone.takeoff()
```
Note: You can run this command automatically during class construction by setting the takeoff preference (kwarg) to True

This automatically makes the drone go up ~80cm into the air, so lets make it go a bit higher by using the up() method!

```py
drone.up(50)
```

This will make the drone go up 50cm, although you can do much more, we will keep it there for now. Moving on, lets make our drone move around as well! Here is a simple overview of our script along with other semantic methods that will make sense:

```py
import tellodji

drone = tellodji.Tello(debug = True)

drone.takeoff()
drone.up(50)
drone.forward(200)
drone.flip_left()
drone.clockwise(180)
drone.forward(200)
drone.land()
```

Here we see more of the basic commands that can be done. The drone:

- Takes off ([Tello.takeoff()](https://github.com/zahtec/tellodji/wiki/Documentation#tellotakeoff))
- Goes up 50cm ([Tello.up()](https://github.com/zahtec/tellodji/wiki/Documentation#telloup))
- Goes forward 200cm ([Tello.forward()](https://github.com/zahtec/tellodji/wiki/Documentation#telloforward))
- Flips towards the left ([Tello.left()](https://github.com/zahtec/tellodji/wiki/Documentation#telloflip_left))
- Rotates clockwise 180 degrees ([Tello.clockwise()](https://github.com/zahtec/tellodji/wiki/Documentation#telloclockwise))
- Goes forward 200cm ([Tello.forward()](https://github.com/zahtec/tellodji/wiki/Documentation#telloforward))
- Lands ([Tello.land()](https://github.com/zahtec/tellodji/wiki/Documentation#telloland))

TelloDji does not stop when the drone lands though, since you could for some reason want to land and then takeoff after a while. For instance if you wanted to go somewhere up high, land, record a video, and then once that video has finished you want to takeoff and come back down again. To completely exit the program you must run the [Tello.exit()](https://github.com/zahtec/tellodji/wiki/Documentation#exiting) method which will (if enabled) land the drone and stop all internal threads. After the [Tello.exit()](https://github.com/zahtec/tellodji/wiki/Documentation#exiting) method is run, the class can no longer be used.

## More examples

For more code examples on how to do certain actions. Here is a list below:

- [A basic program doing a few things and demonstrating preferences](https://github.com/zahtec/tellodji/blob/main/examples/basic.py)
- [Flipping around](https://github.com/zahtec/tellodji/blob/main/examples/flipper.py)
- [Using Tello mission pads with your drone](https://github.com/zahtec/tellodji/blob/main/examples/mission_pad.py)
- [Taking a photo with the drone](https://github.com/zahtec/tellodji/blob/main/examples/photo.py)
- [Taking a photo and editing it with Pillow](https://github.com/zahtec/tellodji/blob/main/examples/photo_edit.py)
- [Capturing video with the drone](https://github.com/zahtec/tellodji/blob/main/examples/video_capture.py)
- [Live-streaming the drones video to a web browser](https://github.com/zahtec/tellodji/blob/main/examples/live.py)

If you feel this tutorial should be extended or more examples should be provided. Feel free to submit an issue or pull request with your changes.