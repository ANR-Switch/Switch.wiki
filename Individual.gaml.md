_Individual.gaml_ is a species that represents a person. The main goal for the individuals is to complete their agenda. An [agenda](https://github.com/ANR-Switch/Switch/wiki/stochastic-population-generation.gaml) is an ordered list of activities. An activity is defined by a place and an hour.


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
  * _transport_trip_ (list\<list>): the trip the individual has to follow to join the activity. The list is like [[string tp_mode, point start_pos, point target_pos]...[]].
  * _trip_pointer_ (int): points towards the actual step of _transport_trip_.

* Reflex

* Action
  * void **setSignal** (float signal_time, string signal_type): a virtual action that has to be implemented by sub species. This action allows sub species to receive signals from the [EventManager](https://github.com/ANR-Switch/Switch/wiki/EventManager.gaml).

* Experiment