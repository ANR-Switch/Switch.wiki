_PrivateTransport.gaml_ is a species that represents transports that can be own by particular. It inherits from [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml). This species contains the commons attibutes and behaviours of all private transports. The private transports are mainly created by [individuals](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml).

* Attributes
  * _passengers_ (list\<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)>): stores all the [passengers](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) presents in this transport. The first [passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml) of this list is considered as the driver and the owner of the vehicule.

* Reflex

* Action
  * void **getIn** (list\<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)> _passengers__): get the passengers in the transport.
  * void **start** (point _start_location_, point _end_location_, graph\<[Crossroad](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml),[Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml)> _road_network__, float _start_time_): action mainly called by [TransportFactory](https://github.com/ANR-Switch/Switch/wiki/TransportFactory.gaml) to create and start a trip. The parameter _road_network__ is the graph on which the transport can travel on.

* Experiment