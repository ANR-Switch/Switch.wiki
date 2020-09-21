_Station.gaml_ is the main station species. This species contains the commons behaviours of all stations (independant from the [public transport](https://github.com/ANR-Switch/Switch/wiki/PublicTransport.gaml) that collect the station).

* Attributes
  * _id_ (string): refers to [GTFS](https://developers.google.com/transit/gtfs/reference?hl=en) stops stop_id. It is initialized during [GTFS data import process](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml).
  * _name_ (string): refers to [GTFS](https://developers.google.com/transit/gtfs/reference?hl=en) stops stop_name. It is initialized during [GTFS data import process](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml).
  * _lines_ (list<[TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml)>): stores all the transports lines which have trips that collect this station. This attributes is particulary convenient when [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) search which station they can join starting from an other. It is initialized during [GTFS data import process](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml).
  * _waiting_passengers_ (map<string, list\<list>>): stores all the [passengers](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) waiting at this station. The map key is a [TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml) id, it corresponds to the line the passengers want to use. The list\<list> stores all the passengers who are waiting for a certain transport line, the structure is like [[Passenger waiting_passenger, Station destination], [...], ...].

* Reflex

* Action
  * void **waitAtStation** ([Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) _p_, string _transportLine_id_, [Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) _destination_): action mainly used by [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) when they want to take a public transport.

* Experiment