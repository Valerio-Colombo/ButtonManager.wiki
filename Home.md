Welcome to the TouchSensing wiki!

This Arduino library can be use to manage a bunch of buttons in different way. For example we can create a slider out of an arbitrary number of adiacent buttons or we can manage the interaction with multiple buttons with ease.

There are two main classes:
* **[Button](https://github.com/Valerio-Colombo/TouchSensing/wiki/Button)** this class represent a normal button but with some extra features.
* **[Slider](https://github.com/Valerio-Colombo/TouchSensing/wiki/Slider)** this class represent a slider/seekbar. It manages a group of button to treat them as a slider/seekbar.

In addition to this classes we have two support enum:
* **State** this enum represent the present state of a Button or a Slider. There are two State
  * **ON** Button/Slider is being pressed.
  * **OFF** Button/Slider is not being pressed.
* **Transition** this enum represent the transition of state of a Button or Slider. There are three Transition
  * **PRESSED** Button/SLider goes from OFF to ON.
  * **RELEASED** Button/Slider goes from ON to OFF.
  * **NONE** Button/Slider State hasn't changed.