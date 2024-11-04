# SharedMemory Class

### *class* SharedMemory.SharedMemory(name, value=None, path=None, size=None, client=False, log=None, silent=False)

Bases: `object`

Shared Memory class.

#### restart()

Restart the shared memory space.

#### close()

Close the shared memory space.

#### setValue(value, mutex=False)

Set the shared memory value.

* **Parameters:**
  * **value** (*any*) – data to add to the shared memory
  * **mutex** (*bool* *,* *optional*) – use mutex or not. Defaults to False.
* **Returns:**
  *bool* – return if value has been updated

#### getValue(mutex=False)

Return the shared memory value.

* **Parameters:**
  **mutex** (*bool* *,* *optional*) – use mutex or not. Defaults to False.
* **Returns:**
  *any* – return data from the shared space

#### getType()

Return data type of shared momory.

* **Returns:**
  *type* – data type

#### getAvailability()

Return the availability of Shared Memory.

* **Returns:**
  *bool* – Shared Memory availability status

#### exportToJSON(path)

Export dict to JSON file.

* **Parameters:**
  **path** (*str*) – file path

#### *static* getSharedMemorySpace()

Get list of all shared memory space.

#### *static* cleanSharedMemorySpace()

Clean all shared memory space.

#### *static* killManager()

Kill all shared memory with the manager.
