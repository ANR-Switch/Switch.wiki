_Global.gaml_ is the main project file, this is where all the simulation is settup.

* Attributes
  * _seed_ (float): giving a value to the random seed allows the simulation to always have the same ending, useful for test purpose.
  * _gas_price_ (float):
  * _subscription_price_ (float):
  * _percentage_of_drivers_ (float):
  * _number_of_users_ (float):
  * _number_of_users_per_hour_ (map\<list\<int>,int>):
  * _ratio_cycleway_ (float):
  * _air_pollution_ (float):
  * _bus_capacity_ (float):
  * _activity_cumulative_stat_ (map\<string, int>):
  * _mode_cumulative_stat_ (map\<string, int>):
  * _bus_freq_ (float):
  * _the_logger_ ([logger](https://github.com/ANR-Switch/Switch/wiki/logger.gaml)): This is the logger that will store all the information about the simulation.
  * _the_event_manager_ ([EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml)): This is the event manager that will manage all the events in the simulation.
  * _shp_roads_ (file): shapefile containing all the roads informations.
  * _shape_ (geometry): redefining the world shape using the road network shape.
  * _optimizer_type_ (string): define the shortest path algorithm to use during the simulation.
  * _memerize_shortest_path_ (bool): if true all the computed shortest path will be stored.
  * _the_outside_ (Outside):
  * _first_activity_h_ (list\<int>):
  * _is_fast_step_ (bool): if true the step is very fast to skip empty hours.
  * _work_buildings_ (list\<[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)>): stores all the buildings where [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) can do the work activity. This attribute is used in [the population generation](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).
  * _home_buildings_ (list\<[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)>): stores all the buildings where [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) can do the stay_at_home activity. This attribute is used in [the population generation](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).
  * _shop_buildings_ (list\<[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)>): stores all the buildings where [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) can do the shopping activity. This attribute is used in [the population generation](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).
  * _school_buildings_ (list\<[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)>): stores all the buildings where [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) can do the study and manage_kid activities. This attribute is used in [the population generation](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).
  * _leisure_buildings_ (list\<[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)>): stores all the buildings where [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) can do the leisure activity. This attribute is used in [the population generation](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).

* Reflex

  * void **end_simulation** (void): end the simulation when _current_date_ = _end_date_.
  * void **manage_step** (void): adjusts the _step_ value to skip empty hours.
  * void **print_time** (void): print day time in the console.

* Action
  * void **global_init** (void): this is where all the simulation parts are initialized. This action creates [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml), [crossroads](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml), [buildings](https://github.com/ANR-Switch/Switch/wiki/Building.gaml), it create a [logger](https://github.com/ANR-Switch/Switch/wiki/logger.gaml) and an [event manager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml). This is also where the public transports informations are imported using [import GTFS.gaml](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml) tool and the [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) generation using [stochastic population generation.gaml](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml).
  * [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml) **getEventTarget** (int _event_index_): return the signal target presents at _event_index_ in _events_map_.
  * void **write_message** (string _mess_): write _mess_ in the console.
  * string **getEventType** (int _event_index_): return the signal message presents at _event_index_ in _events_map_.
  * [Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml) **get_living_place** (int _it_bd_, map\<int,[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)> _bds_):
  * [Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml) **get_working_place** (int _it_bd_, map\<int,[Building](https://github.com/ANR-Switch/Switch/wiki/Building.gaml)> _bds_):
  * void **update_weather** (void):
  * void **update_number_of_users_per_hour** (void):
  * list\<[Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml)> **manage_list_int** (string _val_):
  * list\<file> **define_shapefiles** (string _file_name_):
  * list\<string> **gather_dataset_names** (string _datasets_folder_path_):
  * string **with_path_termination** (string _p_):

* Experiment