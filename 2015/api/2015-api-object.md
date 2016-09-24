# __NAME__

dlibrary.object - Used for all object related stuff, except for plug-in objects.

# __CLASSES__

builtins.object
    AbstractHandle
        AbstractObject
            Line
            Viewport
        Record
        RecordField

## class __AbstractHandle__
****************************************

### __descriptors__
****************************************
#### __handle__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


## class __AbstractObject__
****************************************

### __descriptors__
****************************************
#### __handle__

#### __layer__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __move__(self, delta_x: float, delta_y: float):


## class __Line__
****************************************

### __descriptors__
****************************************
#### __begin__

#### __end__

#### __handle__

#### __layer__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __create__(point1: tuple, point2: tuple):


#### def __get__(line_handle):


#### def __move__(self, delta_x: float, delta_y: float):


## class __Record__
****************************************

### __descriptors__
****************************************
#### __handle__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __get_field__(self, index: int) -> RecordField:


## class __RecordField__
****************************************
We will use the record handle to get the data out of the field.


### __descriptors__
****************************************
#### __handle__

#### __name__

### __methods__
****************************************
#### def __\__init__\__(self, handle, index: int):


## class __Viewport__
****************************************

### __descriptors__
****************************************
#### __handle__

#### __layer__

#### __scale__

#### __title__

### __methods__
****************************************
#### def __\__init__\__(self, handle):


#### def __move__(self, delta_x: float, delta_y: float):

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\object.py

