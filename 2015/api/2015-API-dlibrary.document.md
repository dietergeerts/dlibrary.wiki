# __NAME__

dlibrary.document - Used for all document related stuff, like units, layers, ....

# __CLASSES__

builtins.object
    AbstractResource
        RecordDefinition
    AbstractResourceList
        RecordDefinitionResourceList
    DefinitionTypeEnum
    Document
    Layer
        DesignLayer
        SheetLayer
    Units

## class __AbstractResource__
****************************************

### __descriptors__
****************************************
#### __name__

### __methods__
****************************************
#### def __\__init__\__(self, handle, name: str):


## class __AbstractResourceList__
****************************************

### __descriptors__
****************************************
#### __names__

### __methods__
****************************************
#### def __\__init__\__(self, resource_type: int, abstract_resource: <built-in function callable>):


#### def __get_resource__(self, name: str) -> AbstractResource:


#### DefinitionTypeEnum
__DefinitionTypeEnum__ = <class 'dlibrary.document.DefinitionTypeEnum'>

## class __DesignLayer__
****************************************

### __descriptors__
****************************************
#### __description__

#### __drawing_area__

#### __name__
For a sheet layer, VW calls this the number!

#### __scale__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __get__(layer_handle):


## class __Document__
****************************************

### __descriptors__
****************************************
#### __design_layers__
:rtype: set(DesignLayer)

#### __filename__

#### __layers__
:rtype: set(Layer)

#### __saved__

#### __sheet_layers__
:rtype: set(SheetLayer)

## class __Layer__
****************************************

### __descriptors__
****************************************
#### __description__

#### __drawing_area__

#### __name__
For a sheet layer, VW calls this the number!

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __get__(layer_handle):


## class __RecordDefinition__
****************************************

### __descriptors__
****************************************
#### __fields__

#### __name__

### __methods__
****************************************
#### def __\__init__\__(self, handle, name: str):


## class __RecordDefinitionResourceList__
****************************************

### __descriptors__
****************************************
#### __names__

### __methods__
****************************************
#### def __\__init__\__(self):


#### def __get_resource__(self, name: str) -> AbstractResource:


## class __SheetLayer__
****************************************

### __descriptors__
****************************************
#### __description__

#### __drawing_area__

#### __name__
For a sheet layer, VW calls this the number!

#### __title__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __get__(layer_handle):


## class __Units__
****************************************

### __methods__
****************************************
#### def __to_area_string__(araa_in_area_units: float, with_unit_mark: bool=False) -> str:


#### def __to_area_units__(area_in_square_inches: float) -> float:


#### def __to_cubic_inches__(volume_in_volume_units: float) -> float:


#### def __to_inches__(length_in_length_units_or_str: float) -> float:

:type length_in_length_units_or_str: float || str

#### def __to_length_string__(length_in_length_units: float, with_unit_mark: bool=False) -> str:


#### def __to_length_units__(length_in_inches_or_str: float) -> float:

:type length_in_inches_or_str: float || str

#### def __to_square_inches__(area_in_area_units: float) -> float:


#### def __to_volume_string__(volume_in_volume_units: float, with_unit_mark: bool=False) -> str:


#### def __to_volume_units__(volume_in_cubic_inches: float) -> float:

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\document.py

