_EventListener.gaml_ is a particular species. The main purpose of this species is to force sub species to implement the **setSignal** action.
The species that inherit EventListener are: [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml), [TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml), [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml).

* Attributes.

* Reflex

* Action
  * void **setSignal** (float signal_time, string signal_type): a virtual action that has to be implemented by sub species. This action allows sub species to receive signals mainly from the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml) but from other species too.

* Experiment