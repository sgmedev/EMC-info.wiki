```python
class Resident(name)
```

### Parameters
- **name** – The name of the town to search for.
#### Raises
- **ResidentNotFound** – The town of the given name was not found in the data.
#### Attributes
- **townless (bool)** – Is the resident **not** in a town?
- **name (string)** – The resident's name.
- **online (bool)** – This one is self-explanatory.
- **pos (X [int], Y [int], Z [int])** – The position of the player. Undefined if `online = False`
- **town (town)** – The town that the resident is in. Undefined if `townless = True`
----
```python
for ... in onlineResidents():
```
#### Returns
- **Resident**