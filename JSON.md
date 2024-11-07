# JSON Structure
It's possible to define the shared memory via a `JSON` file.

## Pre-defined data
```json
{
    "basic_data": [
        10,
        1234.5678,
        true,
        "Hello World"
    ],
}
```
## Defined by structure
* `list`: value corresponds to the number of element inside the array (will be improved soon)
* `nparray`: (__WARNING__: it will initialized the shared memory with `numpy.zeros`, size can be insuffisant)
  * First value defines the data shape
  * Second value defines the type

```json
{
    "structured_data": {
        "_LIST": 10,
        "_NPARRAY": [
            [
                4,
                4,
                2
            ],
            "uint8"
        ]
    }
}
```