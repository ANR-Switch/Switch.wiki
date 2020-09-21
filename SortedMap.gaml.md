_SortedMap.gaml_ is a species that manages to always represents a sorted list of lists.

* Attributes
  * _data_ (list\<list>): this is where all the data is stored, this attributes is type list<list> so the SortedMap can manage collection as input structure. The first element of the each input list has to a float, this float is the element on which _data_ is sorted.

* Reflex

* Action
  * void **add** (list _list_to_add_): add the input _list_to_add_ in _data_ using [insertion sort algorithm](https://en.wikipedia.org/wiki/Insertion_sort).
  * list **get** (int _index_): return the _data_ element presents at _index_.
  * bool **isEmpty** (void): return true if _data_ is empty, return false if not.
  * list **remove** (int _index_): remove the element presents at _index_ from _data_.
  * int **indexSearch** (float _sorted_number_): implementation of iterative [dichotomic search](https://en.wikipedia.org/wiki/Dichotomic_search), return an int _i_ like: _data[i][0]_ <= _sorted_number_ and _data[i+1][0]_ > _sorted_number_ . This action is used by **add** action. /!\ if there is no element in _data_ inferior to _sorted_number_ then **indexSearch** returns -1.

* Experiment