_Passenger.gaml_ is a species that represents a person on board in a transport. The main goal for this species is to collect data about trips and transports. The main part of passengers behaviour is implemented in sub species [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml). Inherits from [EventListener](https://github.com/ANR-Switch/Switch/wiki/EventListener.gaml).


* Attributes.

  * _current_car_ ([Car](https://github.com/ANR-Switch/Switch/wiki/Car.gaml)): the car where the passenger actually is. If the passenger is not in a car then _current_car_ = _nil_.
  * _current_bike_ ([Bike](https://github.com/ANR-Switch/Switch/wiki/Bike.gaml)): the bike where the passenger actually is. If the passenger is not in a bike then _current_bike_ = _nil_.
  * _current_walk_ ([Walk](https://github.com/ANR-Switch/Switch/wiki/Walk.gaml)): the legs where the passenger actually is. If the passenger is not in possession of legs then _current_walk_ = _nil_.
  * _car_place_ (point): point towards where the possessed car is parked.
  * _bike_place_ (point): point towards where the possessed bike is parked.
  * _status_ (string): can take the values : "go to trip","passenger","driving","arrived","activity",nil. This attributes shows what the passenger is actually doing.
  * _times_spent_in_jammed_roads_ (list \<float>): stores times spend in jams during trips done.
  * _time_start_waiting_at_station_ (float): the time where the passenger started to wait at a [station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml).
  * _last_start_time_ (float): last trip start.
  * _last_theoric_trip_time_ (float): last theoric trip time computed.
  * _last_late_time_ (float): last late time computed.
  * _times_in_transport_ (map\<string,list\<pair\<float,float>>>): stores times spend in different [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml).

* Reflex

* Action
  * void **addTimeSpentInJams** (float _time_in_jams_): action called by [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) to add times in _times_spent_in_jammed_roads_.
  * void **addTransportTravelTime** ([Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) _t_, float _practical_travel_time_, float _theoric_travel_time_): action called by [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) to add times in _times_in_transport_.

* Experiment