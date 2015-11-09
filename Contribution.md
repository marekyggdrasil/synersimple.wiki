# Contribution

If you would like to contribute to `synersimple` project, here are list if things that should be improved or fixed.

* SSL encryption

This will allow to use `synersimple` anywhere without worrying if someone will sniff out content of clipboard or password we are typing.

* auto-detect screen resolution for simpler configuration

Screen resolution on Y axis is not really needed, X axis is required to know if control should be switched to another computer. If the length of the screen could be automatically detected, one line of configuration could be saved making the project easier to setup.

* make it possible to use all keyboard keys

This requires contributing to [RobotJS](https://github.com/octalmage/robotjs) library. New keys are being added continuously through development process, it takes time as they are being tested cross platform before merge.

* auto-detect input devices

Precising in `conf.json` which input devices represent mouse and keyboard is time consuming, may be not so easy to do for inexperienced users and most important, those input events may be attributed dynamically, so it is possible that `conf.json` will have to be changed every time user reboots his computer.

Simple solution could be reading all input deviced using `input-event` library, just like it is done now, requesting user to move the device he intends to use as mouse and attributing this input event which will react with a callback, same to keyboard. Another possible solution could be to listen to all devices anyway.