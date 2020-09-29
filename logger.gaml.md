_logger.gaml_ is a species that stores all the informations for export purposes.

* Attributes.

  * _time_step_ (float): this is the time slot value, all the data collected by the logger during a day are divided in time slots.

  * _late_times_by_transports_modes_during_day_ (map\<string, map\<string,[SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)>>): stores all the informations about late delays. The first key is a string corresponding to the day time when the data is collected, this key is computed by **getKey**. The second key is the concerned [transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) name.

  * _speed_by_transports_modes_during_day_ (map\<string, map\<string,[SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)>>): stores all the informations about [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) speeds. The first key is a string corresponding to the day time when the data is collected, this key is computed by **getKey**. The second key is the [transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) name.

  * _road_occupations_ratios_during_day_ (map\<string,[SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)>): stores all the informations about [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) occupation. The first key is a string corresponding to the day time when the data is collected, this key is computed by **getKey**.

  * _bus_waiting_during_day_ (map\<string,[SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)>): stores all the informations about [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) waiting at [stations](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) for a [bus](https://github.com/ANR-Switch/Switch/wiki/Bus.gaml). The first key is a string corresponding to the day time when the data is collected, this key is computed by **getKey**.

* Reflex

  * void **getRoadStats** (void): reflex triggered each _time_step_, this reflex captures the roads occupation ratios if they have at least a [transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) on them.
  * void **saveDataCSV** (void): reflex triggered at the end of a day, this reflex save in multiple CSV files, agregated data about its attributes. The files are saved in a new directory _dataset_+"/output_data/.

* Action
  * void **registerEvent** (float _signal_time_, EventListener _signal_target_, string _signal_type_): action that stores event in a _events_map_.
  * [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml) **getEventTarget** (int _event_index_): return the signal target presents at _event_index_ in _events_map_.
  * float **getEventTime** (int _event_index_): return the signal time presents at _event_index_ in _events_map_.
  * string **getEventType** (int _event_index_): return the signal message presents at _event_index_ in _events_map_.

* Experiment