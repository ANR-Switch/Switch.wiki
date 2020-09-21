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
  * _present_pedestrians_ (list\<[Walk](https://github.com/ANR-Switch/Switch/wiki/Walk.gaml)>): stores all the pedestrians using this road, it could be as the sidewalk. 
  * _present_bikes_ (list\<[Walk](https://github.com/ANR-Switch/Switch/wiki/Bike.gaml)>): stores all the bikes using this road.
  * _present_transports_ ([Queue](https://github.com/ANR-Switch/Switch/wiki/Queue.gaml)):
  * _waiting_transports_ ([SortedMap](https://github.com/ANR-Switch/Switch/wiki/SortedMap.gaml)):

* Reflex

* Action
  * void **add** (list _list_to_add_): concat the input _list_to_add_ at the end of _queue_.
  * list **element** (void): return _queue_ first element.
  * bool **isEmpty** (void): return true if _queue_ is empty, return false if not.

* Experiment