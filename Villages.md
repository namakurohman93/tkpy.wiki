# Villages  
###### _class_ tkpy.villages.Villages(_client_)  
A dict like object for storing `Village` object.  
**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.

**Methods** :  
- `Villages.`**pull**()  
Pulling villages data from Travian: Kingdom.  

- `Villages.`**get_capital_village**()  
Find capital village.  
**return**: `Village` object
---

# Village
###### _class_ tkpy.villages.Village(_client, data_)  
Represent of Village object. This class is where village data stored.  
> **Note**:  
> Instantiate `Village` object is not recommended,  
> you should create `Village` object through `Villages.pull` method.  

**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.
- **data** - `dict` that contains village data.

**method** :  
- `Village.`**pull**()  
Pulling village data.

- `Village.`**send_attack**(_x=None, y=None, units=None, target_id=None, check_target=True_)  
Send request to Travian: Kingdom for attacking another village.  
**Parameters** :
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
    - **target_id** - `int` or `str` (optional) `target id` of target.  
    - **check_target** - `boolean` (optional) whether check target or not.
**return** : `dict`

- `Village.`**send_raid**(_x=None, y=None, units=None, target_id=None, check_target=True_)  
Send a request to Travian: Kingdom for raiding another village.  
**Parameters** :
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
    - **target_id** - `int` (optional) `target id` of target.  
    - **check_target** - `boolean` (optional) whether check target or not.
**return** : `dict`

- `Village`.**send_defend**(_x=None, y=None, units=None, redeploy_hero=False, target_id=None, check_target=True_)  
Send a request to Travian: Kingdom for defending another village.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
    - **redeploy_hero** - `boolean` (optional) it used for changing hero's home.
    - **target_id** - `int` (optional) `target id` of target.  
    - **check_target** - `boolean` (optional) whether check target or not.
**return** : `dict`

- `Village.`**send_spy**(_x=None, y=None, amount=0, mission="resources", target_id=None, check_target=True_)  
Send a request to Travian: Kingdom for spying another village.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **amount** - `int` (optional) amount of spy units that want to sent. _(default=0)_  
    - **mission** - `str` (optional) type of spy mission, it is either `'resources'` or `'defend'`. _(default='resources')_  
    - **target_id** - `int` (optional) `target id` of target.  
    - **check_target** - `boolean` (optional) whether check target or not.
**return** : `dict`

- `Village.`**send_siege**(_x=None, y=None, units=None, targetId=None, check_target=True_)  
Send a request to Travian: Kingdom for siege another village.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
    - **target_id** - `int` (optional) `target id` of target.  
    - **check_target** - `boolean` (optional) whether check target or not.
**return** : `dict`

- `Village.`**send_farmlist**(_listIds_)  
Send a request to Travian: Kingdom for sent a list of farmlist.  
**Parameters** :
    - **listIds** - `list` list of farmlist id that want to sent.  
**return** : `dict`

- `Village.`**upgrade**(_building_)  
Send a request to Travian: Kingdom for upgrade building.  
**Parameters** :  
    - **building** - `BuildingType` building type that want to upgrade.  
**return** : `dict`

- `Village.`**construct**(_building_)  
Send a request to Travian: Kingdom for construct building.  
**Parameters** :  
    - **building** - `BuildingType` building type that want to construct.  
**return** : `dict`

**Properties** :  
- `Village.`**id**  
Property for village id.  
**return** : `int`  

- `Village.`**name**  
Property for village name.  
**return** : `str`  

- `Village.`**coordinate**  
Property for coordinate village.  
**return** : `tuple`  

- `Village.`**is_main_village**  
Property for check if village is main village or not.  
**return** : `boolean`  

Usage:
```python
v = Villages(driver)
v.pull()

my_first_village = v['my first village']
my_first_village.id
537313000

my_first_village.name
'my first village'

my_first_village.coordinate
(0, 0)

my_first_village.isMainVillage
True

my_first_village.attack(1, 1, units={'1': -1, '11': 1})
{...}
```
