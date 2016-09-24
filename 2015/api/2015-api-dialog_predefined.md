# __NAME__

dlibrary.dialog_predefined - Used for predefined dialogs. Also for use by other modules.

# __CLASSES__

builtins.object
    Alert
        PlugInFileFileNotFoundErrorAlert
        PlugInFileOsErrorAlert
        PlugInFilePermissionErrorAlert
        PlugInFileVsExceptionAlert
    AlertType

## class __Alert__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, alert_type: int, text: str, advice: str=''):


#### def __show__(self):


#### AlertType
__AlertType__ = <class 'dlibrary.dialog_predefined.AlertType'>

## class __PlugInFileFileNotFoundErrorAlert__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, filename: str):


#### def __show__(self):


## class __PlugInFileOsErrorAlert__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, filename: str):


#### def __show__(self):


## class __PlugInFilePermissionErrorAlert__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, filename: str):


#### def __show__(self):


## class __PlugInFileVsExceptionAlert__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, plugin_name: str):


#### def __show__(self):

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\dialog_predefined.py

