_Individual.gaml_ is a species that represents a person. The main goal for the individuals is to complete their agenda. An [agenda](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml) is an ordered list of activities. An activity is defined by a place and an hour. Inherits from [Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml).


* Attributes.

  * _day_agenda_ (list\<list>): the individual agenda for the day.
  * _current_activity_ (predicate): the actual activity.
  * _waiting_activity_ (predicate): the next activity.
  * _joining_activity_ (bool): equals true if the individual is driving to join the activity place, equals if not.
  * _work_place_ (point): the individual work place.
  * _home_place_ (point): the individual home place.
  * _school_place_ (point): the individual school place.
  * _shopping_place_ (point): the individual shopping place.
  * _leisure_place_ (point): the individual leisure place.
  * _times_to_join_activity_ (list\<list>): all the trip times made to join activities.
  * _times_spent_in_activity_ (list\<list>): all the times spent in activities.
  * _transport_trip_ (list\<list>): the trip the individual has to follow to join the activity. The list is like [[string tp_mode, point start_pos, point target_pos]].
  * _trip_pointer_ (int): points towards the actual step of _transport_trip_.

* Reflex

* Action
  * void **registerNextActivity** (void): Registers the next activity with the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml) according to _day_agenda_. This action register an event with the timer defined in _day_agenda_ and the message is the activity name.
  * void **setSignal** (float _signal_time_, string _signal_type_): This action allows the transports to react to signals send by the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml) and other species. The recognized signals are: 
    * "working","eating","staying at home","leisure","studying","manage kid","shopping" are signals received from the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml). They correspond to activities registered by **registerNextActivity**. 
    * "arrived","passenger","transport full" are signals received from [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml). "passenger" notify the individual that he's actually just a passenger and "transport full" notify the individual that a public transport could not collect him because it was full.
  * void **compute_transport_trip** (point _excution_time_): Compute trip steps to follow for joining the _target__ destination. **compute_transport_trip** use **transport_choice** to choose the transport to use for this trip. The computed steps are stored in _transport_trip_.
  * void **executeTripPlan** (float _target__): Follow each step from the current _transport_trip_.
  * string **transport_choice** (void): return the transport to use for a trip.
  * void **useCar** (void): create a car and give it trip parameters. This action modify super species [Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) attribute _current_car_. The individual will be notified by "arrived" when the trip is over.
  * void **useCar** (void): create a bike and give it trip parameters. This action modify super species [Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) attribute _current_bike_. The individual will be notified by "arrived" when the trip is over.
  * void **useCar** (void): create legs and give it trip parameters. This action modify super species [Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) attribute _current_walk_. The individual will be notified by "arrived" when the trip is over.
  * bool **hasCar** (void): return true if the individual has a car, return false if not.
  * bool **hasBike** (void): return true if the individual has a bike, return false if not.

* Experiment