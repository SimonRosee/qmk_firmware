# simax69

![simax69](imgur.com image replace me!)

*A short description of the keyboard/project*

* Keyboard Maintainer: [SimonRosee](https://github.com/SimonRosee)
* Hardware Supported: *The PCBs, controllers supported*
* Hardware Availability: *Links to where you can find this hardware*


Flashing example for this keyboard:
qmk setup
qmk compile -kb simax69 -km default
qmk flash simax69_default.hex
Reset keyboard to bootloader stage (push reset button or function_layer_1 + function_layer_2 + R)

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 3 ways:

* **Physical reset button**: Briefly press the button on the back of the PCB - some may have pads you must short instead
