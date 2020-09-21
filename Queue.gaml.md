_Queue.gaml_ is a species that represents FIFO queue.

* Attributes
  * _queue_ (list<list>): this is where all the data is stored, this attributes is type list<list> so the queue can manage collection as input structure.

* Reflex

* Action
  * void **add** (list _list_to_add_): concat the input _list_to_add_ at the end of _queue_.
  * list **element** (void): return the _queue_ first element.
  * bool **isEmpty** (void): return true if _queue_ is empty, return false if not.

* Experiment