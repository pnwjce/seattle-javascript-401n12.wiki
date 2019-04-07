**Event-driven Programming**

**Vocab -**

Event Handler - a callback function that is called by the event being triggered

Main Loop - listens for event triggers and calls the associated event handler for the event

EventEmitter - node module that can help speed up your event handling process (also EventEmitter2, and EventEmitter3 are an option that promise even faster event handling)

eventEmitter.once() - the event will be invoked only once

eventEmitter.on() - the event will be invoked everytime
