_Road.gaml_ is a species that represents the links of network graph.

* Attributes
  * _type_ (string): refers to [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data tag. It represents whats kind of road it is.
  * _urban_context_ (string): shows if this road is more in an urban or interurban context. Used with _type_ attributes it can provides accurate information about speed limit when it is not given by [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) data.
  * _junction_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road is part of a roundabout or not.
  * _start_node_ ([Crossroad](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml)): entry crossroad of the road.
  * _end_node_ ([Crossroad](https://github.com/ANR-Switch/Switch/wiki/Crossroad.gaml)): exit crossroad of the road.
  * _max_speed_ (float): road speed limit, obtained from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data or collected from _road_speed_ map presents in [Constants.gaml](https://github.com/ANR-Switch/Switch/wiki/Constants.gaml) using road _type_, _weather_ and _urban_context_.
  * _avg_speed_ (float): road average speed. This value allows to agregate roads infrastructures impacting traffic speed. This value is computed using coefficient from _road_speed_avg_coef_ map presents in [Constants.gaml](https://github.com/ANR-Switch/Switch/wiki/Constants.gaml).
  * _nb_lanes_ (int): the number of lane in the road.
  * _one_way_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road is oneway or not.
  * _foot_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road can be used by pedestrians or not.
  * _bicycle_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road can be used by bikes or not.
  * _access_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road can be used by cars or not.
  * _bus_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if this road can be used by buses or not.
  * _parking_lane_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if there is parking spots on this road or not.
  * _sidewalk_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if there is a sidewalk or not.
  * _cycleway_ (string): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. It tells if there is a bicycle way on the side of the road.
  * _size_ (float): information collected from [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap) roads data. This is the size of the road (in meter).
  * _output_flow_capacity_ (float): the minimal time between two vehicules leaving the road (in second). This value is collected from _output_flow_ map presents in [Constants.gaml](https://github.com/ANR-Switch/Switch/wiki/Constants.gaml) using road _type_.  
  * _max_capacity_ (float): the road maximum storage capacity (in meter). This value is computed like _max_capacity_ = _size_ * _nb_lanes_. This capacity can't be less than 15meters so even the largest [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) can drive on it.
  * _current_capacity_ (float): the actual road storage capacity (in meter). This value is computed using _max_capacity_ decreased by each [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) _size_ present on the road.
  * _is_jammed_ (bool): equals true if the road is jammed equals false if not. A road is jammed if _occupation_ratio_ is greater than _jam_threshold_ (a value presents in [Parameters.gaml](https://github.com/ANR-Switch/Switch/wiki/Parameters.gaml)).
  * _occupation_ratio_ (float): value computed like: _occupation_ratio_ = _current_capacity_ / _max_capacity_ .
  * _present_pedestrians_ (list\<[Walk](https://github.com/ANR-Switch/Switch/wiki/Walk.gaml)>): stores all the pedestrians using this road, it could be seen as the sidewalk. 
  * _present_bikes_ (list\<[Bike](https://github.com/ANR-Switch/Switch/wiki/Bike.gaml)>): stores all the bikes using this road.
  * _present_transports_ ([Queue](https://github.com/ANR-Switch/Switch/wiki/Queue.gaml)): stores transports in a queue with FIFO behaviour.
  * _present_buses_ ([Queue](https://github.com/ANR-Switch/Switch/wiki/Queue.gaml)): stores buses in a queue with FIFO behaviour.
  * _waiting_transports_ ([SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)): stores entering requests sorted by received times.

* Reflex

* Action
  * void **enterRequest** ([Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) _t_, float _request_time_): action called by [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) when they want to enter in the road. This action check if there is enough capacity to accept _t_. If the road don't have the capacity to store _t_ then _t_ is registered in _waiting_transports_ with its _request_time_.
  * void **acceptTransport** (float _entry_time_): action called when a [transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) leave the road and then free space on the road. **acceptTransport** will notify the oldest transport stored in _waiting_transports_ that it can now enter the road. The action let enter transports until the road is full.
  * void **queueInRoad** ([Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) _t_, float _entry_time_): action called by [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) when they were notified by the road they can enter it. This action store _t_ in the right structure depending on its type, for exemple, if _t_ is a [Bike](https://github.com/ANR-Switch/Switch/wiki/Bike.gaml), it will be stored in _present_bikes_.
  * void **leave** ([Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) _t_, float _signal_time_): action called by [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) when they leave the road. This action free space and call **acceptTransport**.
  * float **getHeadPresentTransportLeaveTime**(void): return the minimal time the transport at the head of the road (_present_transports_ head) can leave the road.
  * [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) **getHeadPresentTransport** (void): return the transport at the head of the road (_present_transports_ head).
  * float **getHeadPresentBusLeaveTime**(void): return the minimal time at the bus at the head of the road (_present_transports_ head) can leave the road.
  * [Bus](https://github.com/ANR-Switch/Switch/wiki/Bus.gaml) **getHeadPresentBus** (void): return the bus at the head of the bus lane (_present_buses_ head).
  * float **getWaitingTimeRequest** (int _index_): return the _request_time_ (given in **enterRequest**) of the transport presents at _index_ in _waiting_transports_.
  * [Transport](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml) **getWaitingTransport**(int _index_): return the transport presents at _index_ in _waiting_transports_.
  * bool **hasCapacity** (float _capacity_): return true if _current_capacity_ > _capacity_, return false if not.

* Experiment