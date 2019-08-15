A Slider is a class that represent a slider/seekbar. In the physical world this class is used to control a sequential collection of buttons which act as a slider/seekbar. This class is very handy when the buttons are attached to a static shift register.

## Costructors
Accepts an array containing digital pins attached to the buttons.\
`Slider(int size, int digitalPin[])`\
**Parameters**
* int size: number of buttons componing the slider.
* int digitalPin[]: array of pins used by slider buttons.
**Returns**
Slider object

Accepts the pins used by a static shift register.\
`Slider(int size, uint8_t latchPin, uint8_t dataPin, uint8_t clockPin)`
* int size: number of buttons componing the slider.
* uint8_t latchPin: pin at which is attached latch pin of the first shift register.
* uint8_t dataPin: pin at which is attached output pin of the first shift register.
* uint8_t clockPin: pin at which is attached clock pin of the first shift register.

## Functions

Returns current transition of the Slider.\
`Transition getTransition()`

State getState();

int getProgress();

int setHoldThreshold(int value);

void updateStatus();