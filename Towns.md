```python
class Town(name)
```

#### Parameters
- **name** – The name of the town to search for.
#### Raises
- **TownNotFound** – The town of the given name was not found in the data.
#### Attributes
- **name (str)** – The name of the town
- **nation (nation)** – the nation that the town is in, undefined if town is not in a nation
- **mayor (resident)** – the mayor of the town
- **pvp (bool)** – pvp status of the town
- **mobSpawns (bool)** – weather or not mobs can spawn in the town without setting it to on for an individual plot
- **explosions (bool)** – weather or not things can explode in the town without setting it manually for a plot
- **fire (bool)** – can things be on fire without changing it for an individual plot
- **capital (bool)** – is the town the capital of its nation
----
```python
for ... in onlineResidents():
```
#### Returns
- **Town**