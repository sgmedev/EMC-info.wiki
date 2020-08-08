# Towns
```python
for ... in towns():
```
Returns towns

---
```python
Town(Name, data(optinal), rdata(optinal))
```
Returns the town with the given name, if no town is found you will get a `TownNotFound` error.
<br/>
`data` and `rdata` are the data it will use to find a town if no data is specified it will get it itself.
#### Attributes
name (str) the name of the town
<br/>
nation (nation) the nation that the town is in, undefined if town is not in a nation
<br/>
mayor (resident) the mayor of the town
<br/>
pvp (bool) pvp status of the town
<br/>
mobSpawns (bool) weather or not mobs can spawn in the town without setting it to on for an individual plot
<br/>
explosions (bool) weather or not things can explode in the town without setting it manually for a plot
<br/>
fire (bool) can things be on fire without changing it for an individual plot
<br/>
capital (bool) is the town the capital of its nation