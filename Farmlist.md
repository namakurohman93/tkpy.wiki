# Farmlist
###### _class_ tkpy.farmlist.Farmlist(_client_)
A dict like object for storing `FarmlistEntry` object.  
**Parameters** :  
- **client** - `primordial.gameworld.Gameworld` object that used for request data.

**Methods** :  
- `Farmlist.`**pull**()  
Pulling farmlist data from Travian: Kingdom.

- `Farmlist.`**create_farmlist**(_name_)  
Create new farmlist.  
**Parameters** :
    - **name** - `str` farmlist name.

- `Farmlist.`**delete_farmlist**(_name_)  
Delete farmlist.  
**Parameters** :
    - **name** - `str` farmlist name.
---

# FarmlistEntry
Represent of farmlist entry. This class is where farmlist entry data stored.  
**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.
- **data** - `dict` that contains farmlist entry data.

**Method** :
- `FarmlistEntry.`**send**(_villageId_)  
Send this farmlist entry from village using village id.  
**Parameters** :
    - **villageId** - `int` village id where this farmlist is sent.
**return** : `dict`

- `FarmlistEntry.`**add**(_villageId_)  
Add village to this farmlist entry using village id.  
**Parameters** :
    - **villageId** - `int` village id that want to be added to this farmlist entry

- `FarmlistEntry.`**toggle**(_villageId_)  
Toggling village from farmlist entry.  
**Parameters** :
    - **villageId** - `int` village id that want to be added to this farmlist entry

- `FarmlistEntry.`**pull**()  
Pulling this farmlist entry data.  

**Properties** :
- `FarmlistEntry.`**id**  
Id of farmlist entry  
**return** : `int`

- `FarmlistEntry`.**name**  
Name of farmlist entry  
**return** : `str`

- `FarmlistEntry.`**villageIds**  
Entry of village id that on this farmlist entry  
**return** : `list` of `str`

- `FarmlistEntry.`**entryIds**  
Entry of entry id that on this farmlist entry  
**return** : `list` of `EntryId`
---

# EntryId
Represent of entry from farmlist. This object contains more detail about entry.  
**Parameters** :
- **client** - `primordial.gameworld.Gameworld` object that used for request data.
- **data** - `dict` that contains entry data.

**Method** :
- `EntryId.`**copy**(_farmlistId_)  
Copying this entry to another farmlist.  
**Parameters** :
    - **farmlistId** - `int` target of farmlist id for this copy.

- `EntryId.`**delete**()  
Delete this entry from farmlist.

