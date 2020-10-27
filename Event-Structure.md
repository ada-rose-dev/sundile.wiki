# event structure
Sundile uses a signal-dispatching system to prevent systems from accidentally interacting with each other in unintended ways. This has the added advantage of ensuring that events happen in the same order every time.

## initialization
On launch, the following events fire:
* initEvent
* windowInitEvent
* simInitEvent

initEvent is called from EventSystem to fire windowInitEvent and simInitEvent.

windowInitEvent is used to pass systems a GLFWwindow*. This is currently requires a static private member of the component class, which is not ideal; this will probably be changed in the future.

simInitEvent is used to initialize systems in general.

## main loop
Once initialization is finished, the EventSystem will fire the following events:
* preStepEvent
* stepEvent
  * SimStepEvent
  * RenderEvent
  * RenderGuiEvent
* postStepEvent

Windows are updated during the preStepEvent.

The stepEvent calls SimStepEvent, which updates all registered systems. Once all registered systems have been updated, the Renderer is updated via RenderEvent. Then, the GUI is updated via RenderGuiEvent.

Finally, during the postStepEvent any necessary termination calls are handled.

## special events
There are several special events that are used to send data between systems.
These include events for sending input signals, GUI events, and project modification events.
Unlike the above events, these are not guaranteed to fire every step.

## custom events
Users should feel free to create custom events to share data between their systems. All you need to do is inherit from the Event struct and you can create and pass your own signals. Users are also welcome to create their own dispatcher systems to be used with all the power of EnTT and sundile's underlying systems. 