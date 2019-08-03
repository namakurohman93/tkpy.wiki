# Map
###### _class_ tkpy.map.Map(_client_)  
A dict like object for storing `Cell`object.  
**Parameters** :
- **client** - `Gameworld` object that used for request data.

**Methods** :  
- `Map.`**pull**()  
Pulling map data from TK.

- `Map.`**village**(_name=None, id=None, default={}_)  
Get `Cell` object based on village name or village id.  
**Parameters** :
    - **name** - `str` (optional) village name.  
    - **id** - `int` (optional) village id.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**coordinate**(_x, y, default={}_)  
Get `Cell` object based on cell coordinate.  
**Parameters** :  
    - **x** - `int` x cell's coordinate.  
    - **y** - `int` y cell's coordinate.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**tile**(_id, default={}_)  
Get `Cell` object using cell id.  
**Parameters** :  
    - **id** - `int` id of cell.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**kingdom**(_name=None, id=None, default={}_)  
Get `Kingdom` object based on their name or id.  
**Parameters** :  
    - **name** - `str` (optional) kingdom name.  
    - **id** - `int` (optional) kingdom id.  
    - **default** - `dict` (optional) when `Kingdom` object not found, will return this value. _(default={})_  
**return**: `Kingdom` object

- `Map.`**player**(_name=None, id=None, default={}_)  
Get `Player` object based on their name or id.  
**Parameters** :  
    - **name** - `str` (optional) player name.  
    - **id** - `int` (optional) player id.  
    - **default** - `dict` (optional) when `Player` object not found, will return this value. _(default={})_  
**return**: `Player` object

**Properties** :  
- `Map.`**cell**  
Generator function that yield `Cell` object.  
**yield**: `Cell` object

- `Map.`**villages**  
Generator function that yield `Cell` object if have village data.  
**yield**: `Cell` object

- `Map.`**tiles**  
Generator function that yield `Cell` object. In game map, it is known as _Abandoned Valley._  
**yield**: `Cell` object

- `Map.`**oasis**  
Generator function that yield `Cell` object if have oasis data.  
**yield**: `Cell` object

- `Map.`**wilderness**  
Generator function that yield `Cell` object. In game map, it is known as _Wilderness._  
**yield**: `Cell` object

- `Map.`**kingdoms**  
Generator function that yield `Kingdom` object.  
**yield**: `Kingdom` object

- `Map.`**players**  
Generator function that yield `Player` object.  
**yield**: `Player` object

Usage:  
```python
m = Map(driver)
m.pull()

robber_hideout = [cell for cell in m.wilderness if 'village' in cell]
tile_5436 = [cell for cell in m.tiles if cell['resType'] == '5436']

inactive_players = [str(player.id) for player in m.players if player.is_active is False]
inactive_village = [village for village in m.village if village['village']['playerId'] in inactive_players]
```
---
# Cell
###### _class_ tkpy.map.Cell(_client, data_)  
Represent of Cell object. This class is where cell data stored.  
> **Note**:
> Instantiate `Cell` object is not recommended,
> you should create `Cell` object through `Map.pull` method.

**Parameters** :
- **client** - `Gameworld` object that used for request data.
- **data** - `dict` object that contains cell data.

**Methods** :  
- `Cell.`**details**()  
Request data to TK for perceive this cell details.  
**return**: `dict`

**Properties** :  
- `Cell.`**id**  
Property for cell id.  
**return**: `int`

- `Cell.`**coordinate**  
Property for cell coordinate.  
**return**: `tuple`
---
# Player
###### _class_ tkpy.map.Player(_client, id, data_)  
Represent of Player object. This class is where player data stored.  
> **Note**:
> Instantiate `Player` object is not recommended,
> you should create `Player` object through `Map.pull` method.

**Parameters** :  
- **client** - `Gameworld` object that used for request data.  
- **id** - `str` player id.  
- **data** - `dict` object that contains player data.

**Methods** :  
- `Player.`**hero_equipment**()  
Send a request to TK to perceive this player hero equipment.  
**return**: `list`

- `Player.`**details**()  
Send a request to TK to percieve this player details information.  
**return**: `dict`

**Properties** :  
- `Player.`**name**  
Property for player name.  
**return**: `str`

- `Player`.**tribe_id**  
Property for player's tribe id.  
**return**: `str`

- `Player.`**is_active**  
Property for player status.  
**return**: `boolean`
---
# Kingdom
###### _class_ tkpy.map.Kingdom(_id, data_)  
Represent of kingdom object. This class is where kingdom data stored.  
> **Note**:
> Instantiate `Kingdom` object is not recommended,
> you should create `Kingdom` object through `Map.pull` method.

**Parameters** :  
- **id** - `str` kingdom id.  
- **data** - `dict` object that contain kingdom data.

**Properties** :  
- `Kingdom.`**name**  
Property for kingdom name.  
**return**: `str`
