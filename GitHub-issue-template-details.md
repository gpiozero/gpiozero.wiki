## How to find your operating system version

If you are using Raspbian, you can see information about your operating system by running `cat /etc/os-release` in a terminal. We just need to know the version name. The current latest version is Raspbian Buster, and the previous version is Raspbian Stretch.

## How to find your Pi model

The Pi model is printed on the board, and you can find it by running `cat /proc/device-tree/model` in a terminal.

## How to find your GPIO Zero version

Open a Python shell and run the following commands to see the version you have:

```python
>>> from pkg_resources import require
>>> require('gpiozero')[0].version
'1.5.1'
``` 

## How to find the [pin factory](https://gpiozero.readthedocs.io/en/stable/api_pins.html) used:

```python
>>> from gpiozero import Device
>>> Device._default_pin_factory()
<gpiozero.pins.rpigpio.RPiGPIOFactory at 0x7fe241df4a20>
``` 

So here the pin factory is `RPiGPIO`.