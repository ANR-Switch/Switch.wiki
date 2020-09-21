_Bike.gaml_ is a species that represents a bike. This species inherits from [PrivateTransport](https://github.com/ANR-Switch/Switch/wiki/PrivateTransport.gaml).

* Attributes

* Reflex

* Action
  * float **getRoadTravelTime** ([Road](https://github.com/ANR-Switch/Switch/wiki/Road.gaml) _r_): redefine this action from [transports](https://github.com/ANR-Switch/Switch/wiki/Transport.gaml). Bikes do not use [BPR](https://www.researchgate.net/figure/The-Bureau-of-Public-Roads-BPR-function-relating-the-travel-time-to-the-flow-It-is_fig2_2173459) to compute their travel time, the use the value computed by **get_freeflow_travel_time**.

* Experiment

