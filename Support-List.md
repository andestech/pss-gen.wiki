[[8.8.2 Arrays]]
> :heavy_check_mark: Template declaration: **array<**_type_, _size_**>** _identifier_ <br>
> :heavy_check_mark: Square declaration: _type_ _identifier_ **[**_size_**]** <br>
> :heavy_check_mark: Support plain-data types (e.g., `int`, `bit`, `enum`, `string`, `struct`, nested array) <br>
> :x: Support plain-data types (e.g., `bool`, `chandle`, `typedef`) <br>
> :x: Support non-plain-data types (e.g., `action` handles, `component`, flow objects, resource objects) <br>
> :x: Initialize each element to the default initial value of the element type <br>
> :heavy_check_mark: Randomizable with `rand` keyword <br>
> :heavy_check_mark: Index operator `[]` <br>
> :heavy_check_mark: Assignment operator `=` <br>
> :heavy_check_mark: Equality operator `==` <br>
> :heavy_check_mark: Inequality operator `!=` <br>
> :heavy_check_mark: Set membership operator `in` <br>
> :heavy_check_mark: `foreach` statement <br>
> :heavy_check_mark: function **int** `size()` <br>
> :heavy_check_mark: function **int** `sum()` <br>
> :heavy_check_mark: function **list<**_type_**>** `to_list()` <br>
> :heavy_check_mark: function **set<**_type_**>** `to_set()` <br>

[[9.6 Primary expressions]]
> :heavy_check_mark: 9.6.1 Bit-selects <br>
> :x: 9.6.1 Part-selects <br>
> :heavy_check_mark: 9.6.2 Selecting an element from a collection (indexing) <br>