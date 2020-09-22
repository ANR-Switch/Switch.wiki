_PublicTransport.gaml_ is a species that represents transports managed by public transport agencies. It inherits from [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml). This species contains the commons attibutes and behaviours of all public transports. The public transports are mainly created by [transport lines](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml)?

* Attributes
  * _trip_id_ (string): refers to [GTFS](https://developers.google.com/transit/gtfs/reference?hl=en) trips trip_id. It is initialized during [GTFS data import process](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml).
  * _transportLine_id_ (string): refers to [GTFS](https://developers.google.com/transit/gtfs/reference?hl=en) routes route_id. It is initialized during [GTFS data import process](https://github.com/ANR-Switch/Switch/wiki/import-GTFS.gaml).
  * _trip_description_ (list\<list>): refers to [GTFS](https://developers.google.com/transit/gtfs/reference?hl=en). This list contains lists that are like [string starting_time, string trip_id, [Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) first_station], it stores all the station this transport has to collect and when.
  * _passengers_ (map<[Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml),list\<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)>>): stores all the passengers present in this transport. The map keys are stations collected by the transport so the passengers are stored according to the station they want to be dropped at.
  * _nb_passenger_ (int): maximal number of passenger that can be stored in this transport.
  * _station_departure_ ([Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml)): the previous [station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) collected by the transport.
  * _station_departure_ ([Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml)): the next [station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) that had to collected by the transport.

* Reflex

* Action
  * void **start** (graph\<[Crossroad](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml),[Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml)> _road_network__, float _start_time_): action mainly called by [TransportFactory](https://github.com/ANR-Switch/Switch/wiki/TransportFactory.gaml). The parameter _road_network__ is the graph on which the transport can travel on.
  * void **joinNextStation** (float _start_time_): create and start a trip to join the next [station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml).
  * void **collectPassenger** ([Station](https://github.com/ANR-Switch/Switch/wiki/Station.gaml) _station_target_, float _collect_time_): collect the [passengers](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) present at _station_target_.

* Experiment