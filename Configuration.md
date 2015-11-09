# Configuration

Several steps of setup are required before you can start to use `synersimple`.

## check server local ip address

`ifconfig`

It figures under *inet addr*. You also need to choose port, most common choice seems to be 3000, although you can choose anything you prefer that is available.

## check input devices

You can simply list available input devices using

`ls /dev/input` 

Symbolic links are available in this directory that allow you to browse them by id or by path.

`ls -l /dev/input/by-id` 

Or else

`ls -l /dev/input/by-path` 

If you still don't know which input corresponds to your keyboard and mouse, you can try different options.

## check screen resolutions

You need to provide screen resolutions for server computer, as well as for side screen computers.

## define xinput device for your mouse

To list available xinput devices use

`xinput list`

Take the id value of the one that corresponds to your mouse. Without it server will not be able to disable mouse when pointer moves to another screen.

## choose hostnames

You should name devices with distinct strings for identification purposes.

## distribute *conf.json* among your computers.

Once you finish your *conf.json* simply copy it to all machines that will act as separate screens. 

On each computer replace root hostname by its own hostname, so that each side screen computer will know as which machine it should log in to server.

## example *conf.json* file.

Following configuration file represents case of three computers, a desktop that controls two laptops as side screens, machine names as *laptop1* is placed on left side and *laptop2* is placed on right side of desktop screen. Both laptops have resolution of screen 1024x768 while desktop screen is 1280x800.

Keyboard input device is `/dev/input/event3` and mouse is `/dev/input/event7`, xinput id for mouse is 9. Desktop local network IP address is 192.168.2.52 and listening port that has been chosen is 3000.

```
{
	"hostname" : "desktop",
	"address" : "192.168.2.52",
	"port" : 3000,
	"mouse" : "event7",
	"keyboard" : "event3",
	"xinput" : 9,
	"resx" : 1280,
	"resy" : 800,
	"network" :
		{
			"left" :
				{
					"hostname" : "laptop1",
					"resx" : 1024,
					"resy" : 768
				},
			"right" :
				{
					"hostname" : "laptop2",
					"resx" : 1024,
					"resy" : 768
				}
		}
}
```
