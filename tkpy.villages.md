# Villages  
###### _class_ tkpy.villages.Villages(_client_)  
A dict like object for storing `Village` object.  
**Parameters** :
- **client** - `Gameworld` object that used for request data.

**Methods** :  
- `Villages.`**pull**()  
Pulling villages data from TK.  

- `Villages.`**get_capital_village**()  
Find capital village.  
**return**: `Village` object

**Properties** :  
- `Villages.`**raw**  
A generator function that yield village raw data from TK.  
**yield**: `dict`  

- `Villages.`**dorps**  
A generator function that yield `Village` object.  
**yield**: `Village` object

Usage:
```python
villages = Villages(client)
villages.pull()
villages['...']
<Village({...})>
```
---
# Village
###### _class_ tkpy.villages.Village(_client, data_)  
Represent of Village object. This is the place where village data stored.  
> **Note**:  
> Instantiate `Village` object is not recommended,  
> you should create `Village` object through `Villages.pull` method.  

**Parameters** :
- **client** - `Gameworld` object that used for request data.
- **data** - `dict` object that contains village data.

**method** :  
- `Village.`**pull**()  
Pulling village data and update it to `Village` object.

- `Village.`**units**()  
Send a request to TK for perceive units that belong to this `Village.`  
**return**: `dict`

- `Village.`**troops_movement**()  
Send a request to TK for perceive troops movement.  
**return**: `list`

- `Village.`**attack**(_x=None, y=None, targetId=None, units=None_)  
Send a request to TK for sent attack to target.  
**Parameters** :
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **targetId** - `int` (optional) `targetId` of target.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
**return** : `dict`

- `Village.`**raid**(_x=None, y=None, targetId=None, units=None_)  
Send a request to TK for sent raid to target.  
**Parameters** :
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **targetId** - `int` (optional) `targetId` of target.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
**return** : `dict`

- `Village`.**defend**(_x=None, y=None, targetId=None, units=None, redeployHero=False_)  
Send a request to TK for sent reinforcement to target.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **targetId** - `int` (optional) `targetId` of target.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
    - **redeployHero** - `boolean` (optional) it used for changing hero's home. _(default=False)_  
**return** : `dict`

- `Village.`**spy**(_x=None, y=None, targetId=None, amount=0, mission='resources'_)  
Send a request to Tk for sent a spy to target.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **targetId** - `int` (optional) `targetId` of target.  
    - **amount** - `int` (optional) amount of spy units that want to sent. _(default=0)_  
    - **mission** - `str` (optional) type of spy mission, it is either `'resources'` or `'defend'`. _(default='resources')_  
**return** : `dict`

- `Village.`**siege**(_x=None, y=None, targetId=None, units=None_)  
Send a request to TK for sent a siege type attack to target.  
**Parameters** :  
    - **x** - `int` (optional) value of `x` coordinate.  
    - **y** - `int` (optional) value of `y` coordinate.  
    - **targetId** - `int` (optional) `targetId` of target.  
    - **units** - `dict` (optional) units dict that want to sent. If not specified, it will sent all units on village except scout.  
**return** : `dict`

- `Village.`**send_farmlist**(_listIds_)  
Send a request to TK for sent a list of farmlist.  
**Parameters** :
    - **listIds** - `list` list of farmlist id that want to sent.  
**return** : `dict`

- `Village.`**upgrade**(_building_)  
Send a request to TK for upgrade building.  
**Parameters** :  
    - **building** - `str` building name that want to upgrade (or construct).  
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

- `Village.`**isMainVillage**  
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
