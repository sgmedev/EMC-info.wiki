```python
class Town(name)
```

#### Parameters
- **name** – The name of the town to search for.
#### Raises
- **TownNotFound** – The town of the given name was not found in the data.
#### Attributes
- **name (str)** – The name of the town.
- **nation (nation)** – The nation that the town is in, undefined if town is not in a nation.
- **mayor (resident)** – The mayor of the town.
- **pvp (bool)** – PVP status of the town.
- **mobSpawns (bool)** – Weather or not mobs can spawn in the town without setting it to on for an individual plot.
- **explosions (bool)** – Weather or not things can explode in the town without setting it manually for a plot.
- **fire (bool)** – Can things be on fire without changing it for an individual plot.
- **capital (bool)** – Is the town the capital of its nation.
- **residents (list)** – A list of residents in the town.
----
```python
for ... in towns():
```
#### Returns
- **Town**