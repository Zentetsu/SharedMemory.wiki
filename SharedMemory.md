<a id="SharedMemory"></a>

# SharedMemory

<a id="SharedMemory.SharedMemory"></a>

## SharedMemory Objects

```python
class SharedMemory()
```

Shared Memory class.

<a id="SharedMemory.SharedMemory.__init__"></a>

#### \_\_init\_\_

```python
def __init__(name: str,
             value: any = None,
             path: str = None,
             size: int = None,
             client: bool = False,
             log: str = None,
             silent: bool = False) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - desired name for the sharing space
- `value` _[type], optional_ - value to share with the other Server. Defaults to None.
- `path` _str, optional_ - path to load JSON file and sharing data inside. Defaults to None.
- `size` _int, optional_ - size in bytes of the shared space. Defaults to None.
- `client` _bool, optional_ - will creat a client or server instance
- `log` _str, optional_ - write log into a file. Defaults to None.
- `silent` _bool, optional_ - silent mode. Defaults to False.


**Raises**:

- `SMMultiInputError` - raise an error when value and path are both at None or initialized

<a id="SharedMemory.SharedMemory.restart"></a>

#### restart

```python
def restart() -> None
```

Restart the shared memory space.

<a id="SharedMemory.SharedMemory.close"></a>

#### close

```python
def close() -> None
```

Close the shared memory space.

<a id="SharedMemory.SharedMemory.setValue"></a>

#### setValue

```python
def setValue(value: any, mutex: bool = False) -> bool
```

Set the shared memory value.

**Arguments**:

- `value` _any_ - data to add to the shared memory
- `mutex` _bool, optional_ - use mutex or not. Defaults to False.


**Returns**:

- `bool` - return if value has been updated

<a id="SharedMemory.SharedMemory.getValue"></a>

#### getValue

```python
def getValue(mutex: bool = False) -> any
```

Return the shared memory value.

**Arguments**:

- `mutex` _bool, optional_ - use mutex or not. Defaults to False.


**Returns**:

- `any` - return data from the shared space

<a id="SharedMemory.SharedMemory.getType"></a>

#### getType

```python
def getType() -> type
```

Return data type of shared momory.

**Returns**:

- `type` - data type

<a id="SharedMemory.SharedMemory.getAvailability"></a>

#### getAvailability

```python
def getAvailability() -> bool
```

Return the availability of Shared Memory.

**Returns**:

- `bool` - Shared Memory availability status

<a id="SharedMemory.SharedMemory.exportToJSON"></a>

#### exportToJSON

```python
def exportToJSON(path: str) -> None
```

Export dict to JSON file.

**Arguments**:

- `path` _str_ - file path

<a id="SharedMemory.SharedMemory.__getitem__"></a>

#### \_\_getitem\_\_

```python
def __getitem__(key: any) -> any
```

Get item value from the shared data.

**Arguments**:

- `key` _any_ - key

<a id="SharedMemory.SharedMemory.__setitem__"></a>

#### \_\_setitem\_\_

```python
def __setitem__(key: any, value: any) -> None
```

Update data of the shared space.

**Arguments**:

- `key` _str_ - key
- `value` _any_ - new key value

<a id="SharedMemory.SharedMemory.__len__"></a>

#### \_\_len\_\_

```python
def __len__() -> int
```

Return the size of the shared data.

**Returns**:

- `int` - size of the shared data


**Raises**:

- `TypeError` - raise an error when this method is called and tha data shared type is not a dict

<a id="SharedMemory.SharedMemory.__contains__"></a>

#### \_\_contains\_\_

```python
def __contains__(key: any) -> bool
```

Check if an element is into the shared data.

**Arguments**:

- `key` _any_ - Element to find


**Returns**:

- `bool` - boolean to determine if the element is or not into the shared data


**Raises**:

- `TypeError` - raise an error when this method is called and tha data shared type is not a dict

<a id="SharedMemory.SharedMemory.__delitem__"></a>

#### \_\_delitem\_\_

```python
def __delitem__(key: any) -> None
```

Remove an element from the shared data.

**Arguments**:

- `key` _any_ - Element to remove


**Raises**:

- `TypeError` - raise an error when this method is called and tha data shared type is not a dict

<a id="SharedMemory.SharedMemory.__repr__"></a>

#### \_\_repr\_\_

```python
def __repr__() -> str
```

Print value of the Client Class instance.

**Returns**:

- `str` - printable value of Client Class instance

<a id="SharedMemory.SharedMemory.getSharedMemorySpace"></a>

#### getSharedMemorySpace

```python
@staticmethod
def getSharedMemorySpace() -> list
```

Get list of all shared memory space.

<a id="SharedMemory.SharedMemory.cleanSharedMemorySpace"></a>

#### cleanSharedMemorySpace

```python
@staticmethod
def cleanSharedMemorySpace() -> None
```

Clean all shared memory space.

<a id="SharedMemory.SharedMemory.killManager"></a>

#### killManager

```python
@staticmethod
def killManager() -> None
```

Kill all shared memory with the manager.

<a id="__init__"></a>