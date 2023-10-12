## PSSv2.0/8.7 Structs
> :x: Unsupport randomizable with `rand` keyword <br>

## PSSv2.0/8.8.2 Arrays
> :heavy_check_mark: Support declaration formats: template, square <br>
> :heavy_check_mark: Support plain-data types: `int`, `bit`, `enum`, `string`, `struct`, nested array <br>
> :x: Unsupport plain-data types: `bool`, `chandle`, `typedef` <br>
> :x: Unsupport non-plain-data types: `action` handles, `component`, flow objects, resource objects <br>
> :x: Unsupport initialize each element to the default initial value of the element type <br>
> :heavy_check_mark: Support randomizable with `rand` keyword <br>
> :heavy_check_mark: Support operators: `[]`, `=`, `==`, `!=`, `in`, `foreach` <br>
> :heavy_check_mark: Support methods: `size()`, `sum()`, `to_list()`, `to_set()` <br>

## PSSv2.0/8.8.3 Lists
> :heavy_check_mark: Support plain-data types: `int`, `bit`, `string` <br>
> :x: Unsupport plain-data types: `enum`, `struct` <br>
> :x: Unsupport randomizable with `rand` keyword <br>
> :heavy_check_mark: Support operators: `[]`, `=`, `==`, `!=`, `in`, `foreach` <br>
> :heavy_check_mark: Support methods: `size()`, `clear()`, `delete()`, `insert()`, `pop_front()`, `push_front()`, `pop_back()`, `push_back()`, `to_set()` <br>
> :x: Unsupport methods: `shuffle()` <br>

## PSSv2.0/9.6 Primary expressions
> :heavy_check_mark: Support `Bit-selects` <br>
> :x: Unsupport `Part-selects` <br>
> :heavy_check_mark: Support `indexing` <br>