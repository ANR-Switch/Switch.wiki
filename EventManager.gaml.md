_EventManager.gaml_ is a particular species. The main purpose of this species is to manage the event paradigm. The event paradigm allows inactive agents to not be called at each step because they have not reflex anymore. 
This species can be seen as an alarm: an agent want to send a message at a specific time to an agent (can be himself), this agent register an event to the EventManager, once the registered time for the message is reached, the EventManager will send the message/signal.

* Attributes.

  * _events_map_ ([SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)): stores all the events sorted by the time they have to be
triggered.

* Reflex

  * void **sendSignal** (void): reflex triggered each step when the _events_map_ is not empty. This reflex send signals to species that inherit from [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml).

* Action
  * void **registerEvent** (float _signal_time_, EventListener _signal_target_, string _signal_type_): action that stores event in a _events_map_.
  * [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml) **getEventTarget** (int _event_index_): return the signal target presents at _event_index_ in _events_map_.
  * float **getEventTime** (int _event_index_): return the signal time presents at _event_index_ in _events_map_.
  * string **getEventType** (int _event_index_): return the signal message presents at _event_index_ in _events_map_.

* Experiment