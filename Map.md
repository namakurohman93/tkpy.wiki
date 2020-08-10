# Map
###### _class_ tkpy.map.Map(_client_)  
Is an object for storing `Cell` object.
**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.

**Methods** :  
- `Map.`**pull**()  
Pulling map data from Travian: Kingdom.

- `Map.`**pull_region_id**(_region_id=[]_)  
Pulling map data from Travian: Kingdom with spesific `region id`.  
**Parameters** :
    - **region_id** - `list` (optional) list of region id that want to be requested.

- `Map.`**gen_tiles**()  
_Generator method_ that _yield_ `Cell` object.  
**yield** : - `Cell` object.

- `Map.`**gen_villages**()  
_Generator method_ that _yield_ `Cell` object that have `village` data on it.  
**yield** : - `Cell` object.

- `Map.`**gen_grey_villages**()  
_Generator method_ that _yield_ `Cell` object that have `village` data on it but already inactive.  
**yield** : - `Cell` object.

- `Map.`**gen_abandoned_valley**()  
_Generator method_ that _yield_ `Cell` object that have `resType` but didn't have `village` data on it.  
**yield** : - `Cell` object.

- `Map.`**gen_oases**()  
_Generator method_ that _yield_ `Cell` object that have `oasis` data on it.  
**yield** : - `Cell` object.

- `Map.`**gen_unoccupied_oases**()  
_Generator method_ that _yield_ `Cell` object that have `oasis` data on it and it is unoccupied.  
**yield** : - `Cell` object.

- `Map.`**gen_wilderness**()  
_Generator method_ that _yield_ `Cell` object that didnt' have any data.  
**yield** : - `Cell` object.

- `Map.`**gen_players**()  
_Generator method_ that _yield_ `Player` object.  
**yield** : - `Player` object.

- `Map.`**gen_kingdoms**()  
_Generator method_ that _yield_ `Kingdom` object.  
**yield** : - `Kingdom` object.

- `Map.`**coordinate**(_x, y, default={}_)  
Get `Cell` object based on cell coordinate.  
**Parameters** :  
    - **x** - `int` x cell's coordinate.  
    - **y** - `int` y cell's coordinate.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**get_tile_by_id**(_cell_id, default={}_)  
Get `Cell` object using cell id.  
**Parameters** :  
    - **id** - `int` id of cell.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**get_village**(_name=None, village_id=None, default={}_)  
Get `Cell` object based on village name or village id.  
**Parameters** :
    - **name** - `str` (optional) village name.  
    - **village_id** - `int` (optional) village id.  
    - **default** - `dict` (optional) when `Cell` object not found, will return this value. _(default={})_  
**return**: `Cell` object

- `Map.`**get_kingdom**(_name=None, kingdom_id=None, default={}_)  
Get `Kingdom` object based on their name or id.  
**Parameters** :  
    - **name** - `str` (optional) kingdom name.  
    - **kingdom_id** - `int` (optional) kingdom id.  
    - **default** - `dict` (optional) when `Kingdom` object not found, will return this value. _(default={})_  
**return**: `Kingdom` object

- `Map.`**slice**(_center, radius_)  
For slicing map based on area of your interest.  
**Parameters** :
    - **center** - `tuple` `x` `y` coordiate of center of sliced map
    - **radius** - `int` radius of sliced map
**return** : `Map` object
---

# Cell
###### _class_ tkpy.map.Cell(_client, data_)  
Represent of Cell object. This class is where cell data stored.  
> **Note**:
> Instantiate `Cell` object is not recommended,
> you should create `Cell` object through `Map.pull` method.

**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.
- **data** - `dict` object that contains cell data.
- **region_id** - `str` region id of this cell.

**Methods** :  
- `Cell.`**req_details**()  
Request data to Travian: Kingdom for perceive this cell details.  
**return**: `dict`

**Properties** :  
- `Cell.`**id**  
Property for cell id.  
**return**: `int`
---

# Player
###### _class_ tkpy.map.Player(_client, playerId, data_)  
Represent of Player object. This class is where player data stored.  
> **Note**:
> Instantiate `Player` object is not recommended,
> you should create `Player` object through `Map.pull` method.

**Parameters** :  
- **client** - `Gameworld` object that used for request data.  
- **playerId** - `str` player id.  
- **data** - `dict` object that contains player data.

**Methods** :  
- `Player.`**req_hero_equipment**()  
Send a request to Travian: Kingdom to perceive this player hero equipment.  
**return**: `list`

- `Player.`**req_details**()  
Send a request to Travian: Kingdom to percieve this player details information.  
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
###### _class_ tkpy.map.Kingdom(_kingdomId, data_)  
Represent of kingdom object. This class is where kingdom data stored.  
> **Note**:
> Instantiate `Kingdom` object is not recommended,
> you should create `Kingdom` object through `Map.pull` method.

**Parameters** :  
- **kingdomId** - `str` kingdom id.  
- **data** - `dict` object that contain kingdom data.

**Properties** :  
- `Kingdom.`**name**  
Property for kingdom name.  
**return**: `str`
