_Transport.gaml_ is the main transport species. This species contains the commons attibutes and behaviours of all transports. Inherits from [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml).

* Attributes
  * _transport_mode_ (string): a string name of corresponding transport mode.
  * _max_speed_ (float): the max speed reachable by the transport (in km/h).
  * _size_ (float): the size of the transport (in meter). This size is used to decrease [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) storage capacity.
  * _max_passenger_ (int): the maximum number of [passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) that fit in the transport.
  * _pos_target_ (point): the transport target.
  * _available_graph_ (graph\<[Crossroad](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml),[Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml)>): the graph representing the roads that the transport can use.
  * _path_to_target_ (list\<[Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml)>): ordered list of [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) to travel on to reach _pos_target_.
  * _last_entry_time_ (float): the last time the transport entered a road.
  * _theoric_trip_time_ (float): the cumulated trip time at free flow speed.
  * _actual_trip_time_ (float): the cumulated real trip_time.
  * _actual_trip_distance_ (float): the cumulated distance achieved by this transport since it was created.
  * _jam_time_ (float): the cumulated trip time spend in jammed roads. 
  * _road_was_jammed_ (bool): return true if the previous road the transport entered in was jammed, return false if not.

* Reflex

* Action
  * void **setSignal** (float _signal_time_, string _signal_type_): action called by [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml). This action allows the transports to react to signals send by the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml). The recognized signals are: the transport can enter the next [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) and the transport is now at the head of its current [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml).
  * void **changeRoad** (float signal): this action manage to leave the current [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) and queue in the next one.
  * void **sendEnterRequest** (float _request_time_): send an enter request to the next [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) in _path_to_target_.
  * void **setEntryTime** (float _entry_time_): action called by [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) when the transport is accepted and can be queued.
  * void **setLeaveTime** (float _leave_time_): action called by [roads](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) to inform the transport when it will be at the head of the [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml).
  * float **getRoadTravelTime** ([Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) _r_): return the travel time needed by the transport to travel _r_. By default, the formula used is the [BPR](https://www.researchgate.net/figure/The-Bureau-of-Public-Roads-BPR-function-relating-the-travel-time-to-the-flow-It-is_fig2_2173459).
  * float **get_freeflow_travel_time** ([Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) _r_): return the travel time needed by the transport to reach the end of _r_ at free flow speed. The formula used is simply _v=d/t_ with _v_ the maximum between _max_speed_ and _r_ speed limit, _d_ the road size and _t_ the time needed to travel _r_.
  * bool **hasNextRoad** (void): return true, if there is another [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) to travel before arriving to the destination, return false if not.
  * [Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) **getNextRoad** (void): return the next [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) to travel according to _path_to_target_.
  * [Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) **getCurrentRoad** (void): return the current [road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml).
  * void **registerDataInfo** (float _add_time_): send to [the logger](https://github.com/ANR-Switch/Switch/wiki/logger.gaml) all the data registered during the trip (_last_entry_time_, _theoric_trip_time_, _actual_trip_time_, _actual_trip_distance_, _jam_time_).
  * void **updatePassengerPosition** (void): update the [passengers](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) positions so the simulation visual window shows people moving around.
  * void **endTrip** (float _arrived_time_): action called when a transport is arrived to its destination.

* Experiment