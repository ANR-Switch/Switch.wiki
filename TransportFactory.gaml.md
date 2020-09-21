_TransportFactory.gaml_ contains all the factory needed to create implemented [Transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml).

* Attributes

* Reflex

* Action
  * [Car](https://github.com/ANR-Switch/Switch/wiki/Car.gaml) **createCar** (point _start_location_, point _end_location_, list<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)> _passengers__, float _start_time_): action mainly used by [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) to create their cars. 
  * [Bike](https://github.com/ANR-Switch/Switch/wiki/Bike.gaml) **createBike** (point _start_location_, point _end_location_, list<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)> _passengers__, float _start_time_): action mainly used by [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) to create their bikes.
  * [Walk](https://github.com/ANR-Switch/Switch/wiki/Walk.gaml) **createWalk** (point _start_location_, point _end_location_, list<[Passenger](https://github.com/ANR-Switch/Switch/wiki/Passenger.gaml)> _passengers__, float _start_time_): action mainly used by [Individual](https://github.com/ANR-Switch/Switch/wiki/Individual.gaml) to create their legs.
  * [Bus](https://github.com/ANR-Switch/Switch/wiki/Car.gaml) **createBus** (string _trip_id_, string _transportLine_id_, list<list> _trip_description_, float _start_time_): action mainly used by [TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml) to create buses. 
  * [Metro](https://github.com/ANR-Switch/Switch/wiki/Metro.gaml) **createMetro** (string _trip_id_, string _transportLine_id_, list<list> _trip_description_, float _start_time_): action mainly used by [TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml) to create metros.
  * [Tram](https://github.com/ANR-Switch/Switch/wiki/Tram.gaml) **createTram** (string _trip_id_, string _transportLine_id_, list<list> _trip_description_, float _start_time_): action mainly used by [TransportLine](https://github.com/ANR-Switch/Switch/wiki/TransportLine.gaml) to create trams.
* Experiment