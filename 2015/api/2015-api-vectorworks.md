# __NAME__

dlibrary.vectorworks - Used for all Vectorworks related stuff, like settings, and for plug-in objects and their setup and working.

# __CLASSES__

builtins.object
    AbstractActivePlugInParameters
    AbstractResetArgs
        CreationResetArgs
        EmptyResetArgs
        ParameterChangedResetArgs
    AbstractWidget
        ParameterWidget
    ActivePlugIn
    ActivePlugInEvent
    ActivePlugInEvents
    ActivePlugInInfo
    ActivePlugInSetup
    ActivePlugInType
    Platform
    Security
    Vectorworks
dlibrary.utility.AbstractXmlFile(builtins.object)
    AbstractActivePlugInDrawingXmlFile
    AbstractActivePlugInPrefsXmlFile

## class __AbstractActivePlugInDrawingXmlFile__
****************************************

### __descriptors__
****************************************
#### __path__

### __methods__
****************************************
#### def __\__init__\__(self):


#### def __load__(self, create_if_not_found: bool=False) -> dict:


#### def __save__(self, content: dict):


## class __AbstractActivePlugInParameters__
****************************************
Vectorworks will always give you the initial values of parameters. So when changing them inside your script,
you'll still get the initial values. Therefore we'll create some sort of cache to remember the current values.


### __methods__
****************************************
#### def __\__init__\__(self):


## class __AbstractActivePlugInPrefsXmlFile__
****************************************

### __descriptors__
****************************************
#### __path__

### __methods__
****************************************
#### def __\__init__\__(self, active_plugin_type: str):

:type active_plugin_type: ActivePlugInType(Enum)

#### def __load__(self, create_if_not_found: bool=False) -> dict:


#### def __save__(self, content: dict):


## class __AbstractResetArgs__
****************************************

## class __AbstractWidget__
****************************************

### __methods__
****************************************
#### def __add__(self, widget_id: int):


## class __ActivePlugIn__
****************************************

### __descriptors__
****************************************
#### __handle__

#### __name__

#### __parameters__

#### __version__

### __methods__
****************************************
#### def __\__init__\__(self):


#### ActivePlugInEvent
__ActivePlugInEvent__ = <class 'dlibrary.vectorworks.ActivePlugInEvent'>

## class __ActivePlugInEvents__
****************************************
Decorator to initialize eventing. Basically it's just telling which def has to be called for which event.


### __methods__
****************************************
#### def __\__call__\__(self, function: <built-in function callable>) -> <built-in function callable>:


#### def __\__init__\__(self, events: dict, with_reset_args: bool=False):


## class __ActivePlugInInfo__
****************************************
Decorator to initialize the active plugin. This should be used on the main run method of the plugin!


### __methods__
****************************************
#### def __\__call__\__(self, function: <built-in function callable>) -> <built-in function callable>:


#### def __\__init__\__(self, version: str):


## class __ActivePlugInSetup__
****************************************
Decorator to setup the active plugin with event-enabled setup things like custom info pallet.


### __methods__
****************************************
#### def __\__call__\__(self, function: <built-in function callable>) -> <built-in function callable>:


#### def __\__init__\__(self, info_pallet: list=None):

:type info_pallet: list[AbstractWidget]

#### ActivePlugInType
__ActivePlugInType__ = <class 'dlibrary.vectorworks.ActivePlugInType'>

## class __CreationResetArgs__
****************************************

## class __EmptyResetArgs__
****************************************

## class __ParameterChangedResetArgs__
****************************************

### __descriptors__
****************************************
#### __name__

### __methods__
****************************************
#### def __\__init__\__(self, index: int):


## class __ParameterWidget__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, parameter: str):


#### def __add__(self, widget_id: int) -> bool:


#### Platform
__Platform__ = <class 'dlibrary.vectorworks.Platform'>

## class __Security__
****************************************
Decorator to secure a function based on the dongle and VW version running.


### __methods__
****************************************
#### def __\__call__\__(self, function: <built-in function callable>) -> <built-in function callable>:


#### def __\__init__\__(self, version: str, dongles: set=None):


## class __Vectorworks__
****************************************

### __descriptors__
****************************************
#### __dongle__

#### __platform__

#### __version__

### __methods__
****************************************
#### def __get_file_path_of_active_document__(self) -> str:


#### def __get_folder_path_of_active_document__(self) -> str:


#### def __get_folder_path_of_plugin_file__(self, filename: str) -> str:

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\vectorworks.py

