A Slider is a class that represent a slider/seekbar. In the physical world this class is used to control a sequential collection of buttons which act as a slider/seekbar. This class is very handy when the buttons are attached to a static shift register.

## Costructors
`Slider(int size, int digitalPin[])` \
Accepts an array containing digital pins attached to the buttons.

**Parameters**
* int size: number of buttons componing the slider.
* int digitalPin[]: array of pins directly used by slider buttons.

**Returns**\
Slider object

***

`Slider(int size, uint8_t latchPin, uint8_t dataPin, uint8_t clockPin)` \
Accepts the pins used by a static shift register.

**Parameters**
* int size: number of buttons componing the slider.
* uint8_t latchPin: pin at which is attached latch pin of the first shift register.
* uint8_t dataPin: pin at which is attached output pin of the first shift register.
* uint8_t clockPin: pin at which is attached clock pin of the first shift register.

**Returns**\
Slider object

**Notes**\
It doesn't matter how many shift register are daisy chained. The only thing that need to change accordingly is the `size` parameter.

## Functions

`Transition getTransition()`\
Returns current Transition of the Slider.

**Returns**
* PRESSED if SLider goes from OFF to ON.
* RELEASED if Slider goes from ON to OFF.
* NONE if Slider State hasn't changed.

***

`State getState()`\
Returns current State of the slider.

**Returns**
* ON if Slider is being pressed.
* OFF if Slider is not being pressed.

***

`int getProgress()`\
Returns current progress of Slider.

**Returns**\
Current value of slider if pressed or returns last progress value if not pressed.
If an invalid number of buttons is pressed the function returns -1.

**Notes**\
The number of steps of the slider is (NumOfButtons*2)-1. Because we count also when user presses two consecutive buttons as a standalone step.
An invalid number of buttons is pressed when non consecutive buttons are pressed or more than two button are pressed.

***

`void setHoldThreshold(int value)`\
Sets minimum amount of milliseconds that must elapse in order to change the progress of the Slider.

**Notes**\
Default value is 150ms.

**Parameters**\
int value: number of milliseconds that must elapse in order to change the progress of the Slider.

**Notes**\
It's like a debouncer setting.

***

`void updateStatus()`\
This function is called to make a reading of the slider and update its status.

**Notes**\
This function must be called every time we want to read the slider. So usually it's placed at the beginning  of the `void loop`.