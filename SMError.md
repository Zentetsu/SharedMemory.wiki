<a id="SMError"></a>

## SMTypeError Objects

```python
class SMTypeError(Exception)
```

CLass focused on catching types that aren't accepted.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMTypeError.__init__"></a>

## Constructor

```python
def __init__(type: type, message: str = " is not accepted.") -> None
```

Class constructor.

**Arguments**:

- `type` _type_ - type that has not been accepted
- `message` _str, optional_ - message. Defaults to " is not accepted.".

<a id="SMError.SMSizeError"></a>

## SMSizeError Objects

```python
class SMSizeError(Exception)
```

Class focused on catching over resizing when data are updated.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMSizeError.__init__"></a>

## Constructor

```python
def __init__(
        message: str = "size of new value exceeds the previous one.") -> None
```

CLass constructor.

**Arguments**:

- `message` _str, optional_ - message. Defaults to "size of new value exceeds the previous one.".

<a id="SMError.SMMultiInputError"></a>

## SMMultiInputError Objects

```python
class SMMultiInputError(Exception)
```

class focused on catching the fact that value adn path are initialized or not.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMMultiInputError.__init__"></a>

## SMMultConstructor

```python
def __init__(message: str = "value xor path must be None.") -> None
```

Class constructor.

**Arguments**:

- `message` _str, optional_ - message. Defaults to None.

<a id="SMError.SMNotDefined"></a>

## SMNotDefined Objects

```python
class SMNotDefined(Exception)
```

Class focused on catching an attempt to access an unintialized shared memory.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMNotDefined.__init__"></a>

## SConstructor

```python
def __init__(name: str, message: str = None) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - shared memory name
- `message` _str, optional_ - message. Defaults to None.

<a id="SMError.SMManagerName"></a>

## SMManagerName Objects

```python
class SMManagerName(Exception)
```

Class focused on catching an attempt to access an unintialized shared memory.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMManagerName.__init__"></a>

## SMConstructor

```python
def __init__(name: str, message: str = None) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - shared memory name
- `message` _str, optional_ - message. Defaults to None.

<a id="SMError.SMAlreadyExist"></a>

## SMAlreadyExist Objects

```python
class SMAlreadyExist(Exception)
```

Class focused on catching an attempt to create an intialized shared memory.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMAlreadyExist.__init__"></a>

## SMAConstructor

```python
def __init__(name: str, message: str = None) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - shared memory name
- `message` _str, optional_ - message. Defaults to None.

<a id="SMError.SMEncoding"></a>

## SMEncoding Objects

```python
class SMEncoding(Exception)
```

Class focused on catching an attempt to create an intialized shared memory.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMEncoding.__init__"></a>

##Constructor

```python
def __init__(name: str, message: str = None) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - shared memory name
- `message` _str, optional_ - message. Defaults to None.

<a id="SMError.SMNameLength"></a>

## SMNameLength Objects

```python
class SMNameLength(Exception)
```

Class focused on catching an attempt to create a shared memory with a name exceeding 14 characters.

**Arguments**:

  Exception (Exception):

<a id="SMError.SMNameLength.__init__"></a>

## SConstructor

```python
def __init__(name: str, message: str = None) -> None
```

Class constructor.

**Arguments**:

- `name` _str_ - shared memory name
- `message` _str, optional_ - message. Defaults to None.
