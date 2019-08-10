Welcome to the TouchSensing wiki!

This library can be use to manage a bunch of buttons in different way. For example we can create a slider out of an arbitrary number of adiacent buttons or we can manage the interaction with multiple buttons with ease.

There are two main classes:
* **Button** this class is like a normal button but with some extra features.
* **Slider** this class is in practice the abstraction of a linear potentiometer. It manages a group of button to treat them as a group.

In addition to this classes we have two support enum:
* **State** this enum represent the present state of a Button or a Slider. There are two State
  * **ON** Button/Slider is being pressed.
  * **OFF** Button/Slider is not being pressed.
* **Transition** this enum represent the transition of state of a Button or Slider. There are three Transition
  * **PRESSED** Button/SLider goes from OFF to ON.
  * **RELEASED** Button/Slider goes from ON to OFF.
  * **NONE** Button/Slider State hasn't changed.