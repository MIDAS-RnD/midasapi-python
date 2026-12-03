# Advanced Options

--- 

## MIDAS_Model

`MIDAS_Model` creates a new, independent copy (instance) of the `midas_civil` library.       
Every function of the library, such as `Model`, `Node`, `Material`, `Section`, `Element`, `Boundary` and `Load`, can be accessed through this instance.    
Because each instance keeps its own data, you can build several models in a single script, each connected with its own MAPI key.    

**`MIDAS_Model(MAPI_Key=None, BaseURL=None)`**

* `MAPI_Key` - MAPI key of MIDAS CIVIL NX. If `None`, the key is read from the registry, as in the main library.
* `BaseURL` - Base URL of MIDAS CIVIL NX. If `None`, it is determined automatically from the MAPI key.


### Example

The script below builds two beam models, one with a nodal load and one with a uniformly distributed load. Each model is sent using its own MAPI key.

```py
from midas_civil import MIDAS_Model

# MODEL 1 : Beam with a nodal load
model_1 = MIDAS_Model('xxxxx111')

model_1.Model.units('KN','M')
model_1.Model.type(1)
model_1.Material.CONC('Concrete','IS(RC)','M25')
model_1.Section.DBUSER('Beam','SB',[0.8,1],useShear=False)
model_1.Load_Case('USER','Beam Load')
model_1.Element.Beam.SE((0,0,0),(10,0,0),10,group='CON_Beam')
model_1.Boundary.Support(model_1.nodesInGroup("CON_Beam")[0],"1010000")     # First node of the beam
model_1.Boundary.Support(model_1.nodesInGroup("CON_Beam")[-1],"0010000")    # Last node of the beam
model_1.Load.Nodal(6,'Beam Load',FZ=-10)                                    # Node 6 is at mid-span
model_1.Model.create()


# MODEL 2 : Beam with a uniformly distributed load (UDL)
model_2 = MIDAS_Model('xxxxx222')

model_2.Model.units('KN','M')
model_2.Model.type(1)
model_2.Material.CONC('Concrete','IS(RC)','M25')
model_2.Section.DBUSER('Beam','SB',[0.8,1],useShear=False)
model_2.Load_Case('USER','Beam Load')
model_2.Element.Beam.SE((0,0,0),(10,0,0),10,group='UDL_Beam')
model_2.Boundary.Support(model_2.nodesInGroup("UDL_Beam")[0],"1010000")     # First node of the beam
model_2.Boundary.Support(model_2.nodesInGroup("UDL_Beam")[-1],"0010000")    # Last node of the beam
model_2.Load.Beam(model_2.elemsInGroup('UDL_Beam'),'Beam Load',value=-1)    # UDL on all beam elements
model_2.Model.create()
```


### Data Transfer

Data can be copied from one `MIDAS_Model` instance (the source) to another (the target). In both methods below, the method is called on the **target** model and the **source** model is passed as the first argument.

#### Merge data

`target_model.mergeData(source_model, 'Node')`

Adds the source model's data to the data already present in the target model. IDs are not renumbered, so we must make sure that IDs (for example Node IDs) do not clash between the two models.

Supports **Node** and **Element** data only.

#### Replace data

`target_model.replaceData(source_model, 'Node')`

Clears the target model's existing data of the selected type and replaces it with the source model's data.

Supports **Node**, **Element**, **Section** and **Material** data.

#### Example

```py
from midas_civil import MIDAS_Model

model_1 = MIDAS_Model('xxxxx111')         # MODEL 1 (source)
model_1.Node(1,1,1,1)

model_2 = MIDAS_Model('xxxxx222')         # MODEL 2 (target)
model_2.Node(3,3,3,3)


# Original data of model_2
print(model_2.Node.json())

# ------------- Terminal output -----------------
# {'Assign': {3: {'X': 3.0, 'Y': 3.0, 'Z': 3.0}}}
# -----------------------------------------------


# Merge: add the nodes of model_1 to the nodes of model_2
model_2.mergeData(model_1,'Node')

print(model_2.Node.json())

# ------------- Terminal output -----------------
# {'Assign': {3: {'X': 3.0, 'Y': 3.0, 'Z': 3.0}, 1: {'X': 1.0, 'Y': 1.0, 'Z': 1.0}}}
# -----------------------------------------------


# Replace: replace the nodes of model_2 with the nodes of model_1
model_2.replaceData(model_1,'Node')

print(model_2.Node.json())

# ------------- Terminal output -----------------
# {'Assign': {1: {'X': 1.0, 'Y': 1.0, 'Z': 1.0}}}
# -----------------------------------------------
```


---

## NX

`NX` holds the settings that control how the library behaves. Set them at the top of your script, after importing the library:

```py
from midas_civil import *

NX.version_check = False
```

### Startup behaviour

* `version_check` - Set to `False` to skip the initial version check.
* `user_print` - Set to `False` to hide the user information that is printed when the first connection is made, for example:

```
╭────────────────────────────────────────────────────────────────────────────────────╮
│     Connected to MIDAS CIVIL NX 2027 (v1.1)          SERVER : Global      │
│     USER : Sumit          COMPANY : MIDAS                                 │
╰────────────────────────────────────────────────────────────────────────────────────╯
```

### Debugging

* `debug_request` - Set to `True` to print the details of every HTTP request the library sends (method, URL, status and response time).
* `debug_requestJSON` - Set to `True` to print the JSON data sent in each HTTP request.
* `debug_response` - Set to `True` to print the JSON data received in response to each HTTP request.

```py
from midas_civil import *

NX.debug_request = True
NX.debug_requestJSON = True
NX.debug_response = True

Model.units()

# >> METHOD : PUT | URL : /db/UNIT | STATUS : 200 | TIME : 0.1112 sec    - HTTP request details
# >> {'Assign': {1: {'FORCE': 'KN', 'DIST': 'M', 'HEAT': 'KJ', 'TEMPER': 'C'}}}   - JSON data sent
# << {"UNIT":{"1":{"FORCE":"KN","DIST":"M","HEAT":"KJ","TEMPER":"C"}}}   - JSON data received
```

* `dispWarning` - Set to `True` to print the warning message returned by MIDAS CIVIL/GEN when a request fails with a 400 error.
* `SAVE_DEBUG_LOG` - Set to `True` to save all terminal output to the file `midas_civil_debug_log.txt`.

### Model creation

* `autoTaperGroup` - Set to `True` to automatically run `Section.TaperedGroup.autoGenerate()` whenever `Model.create()` is run.

### Requests

* `OFFLINE` - Set to `True` to stop the library from sending any HTTP requests. This lets you test your Python code without sending any data to the model.
* `SEND_IN_CHUNKS` - The MIDAS API server accepts a maximum of 7 MB of JSON data per request, so a very large request (for example, thousands of tendons) may exceed the limit. Set to `True` to split the JSON into smaller chunks and send them one after another.
* `SYS_EXIT_ON_ERROR` - By default, the library calls `sys.exit(0)` when an error occurs while sending a request. Set to `False` to continue running instead.

### Terminal output

* `SHOW_OUPTUT_IN_TERMINAL` - Set to `False` to disable all terminal output from the library.


---

## MIDAS_Configure

**`MIDAS_Configure(data: _configField, value: bool)`**
 
Changes made through `NX` apply only to the script that is currently running.      
`MIDAS_Configure` does two things: it saves the option in the config file, so it is used in every **future** session, and it applies the option to the current session as well.

```py
# Sample configuration: disable terminal output and don't exit on error (useful for LLMs).
MIDAS_Configure("SHOW_OUPTUT_IN_TERMINAL", False)
MIDAS_Configure("SYS_EXIT_ON_ERROR", False)
```


---