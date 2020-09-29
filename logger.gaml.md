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
  * void **addDelayTime** (string _transport_type_, float _add_time_, float _delay_): action called by [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) in **endTrip**, adds _delay_ in _late_times_by_transports_modes_during_day_.
  * void **addSpeed** (string _transport_type_, float _add_time_, float _speed_): action called by [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) in **endTrip**, adds _speed_ in _late_times_by_transports_modes_during_day_.
  * void **addOccupationRatio** (float _add_time_, float _occup_ratio_): action called by **getRoadStats** reflex, adds _occup_ratio_ in _road_occupations_ratios_during_day_.
  * void **addStationWaiting** (float _add_time_, float _waiting_time_): action called by [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml), adds _waiting_time_ in_bus_waiting_during_day_.
  * string **getStatsBuff** (list\<float> _data_list_): return a string containing all the main statistics computed on _data_list_.
  * string **getKey** (float _add_time_): return a key for attributes maps. This key points towards the correct time slot according _add_time_.

* Experiment