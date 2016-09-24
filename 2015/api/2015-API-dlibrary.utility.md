# __NAME__

dlibrary.utility - Used for all other, utility, stuff that can't be placed in one of the other modules.

# __CLASSES__

builtins.BaseException(builtins.object)
    VSException
builtins.object
    AbstractObservableWithDependencies
        ObservableCommand
        ObservableMethod
    AbstractPropertyClassDecorator
    AbstractViewModel
    AbstractXmlFile
    Convert
    Event
    Math
    ObservableField
        LinkedObservableField
    ViewModelList
    XmlDict
    XmlFileDefaults
    XmlFileLists
    XmlFileVersioning
builtins.type(builtins.object)
    SingletonMeta
collections.UserList(collections.abc.MutableSequence)
    ObservableList
        LinkedObservableList

## class __AbstractObservableWithDependencies__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self, dependant_observables: list=None):


## class __AbstractPropertyClassDecorator__
****************************************
Abstract base class for class decorators which adds a property to the class.


### __methods__
****************************************
#### def __\__call__\__(self, cls):


#### def __\__init__\__(self, property_value):


#### def __has_decorator__(cls, obj: object):


## class __AbstractViewModel__
****************************************

### __descriptors__
****************************************
#### __model__

### __methods__
****************************************
#### def __\__init__\__(self, model: object):


## class __AbstractXmlFile__
****************************************
Class used for setting up files with properties through decorators. This way, plugins can decide how their xml
files will behave by just setting the appropriate decorators, as these settings can be plugin version dependant.
Loading will correct xmltodict output, so we can expect always the same things:
    - If an element has nothing (empty), xmltodict gives back None, we prefer an empty dict.
    - If an element has only inner text, xmltodict gives back a str, we prefer a dict with #text.
So the contents will start with a dict and contains only dicts and lists down the road with no lists in lists!


### __descriptors__
****************************************
#### __path__

### __methods__
****************************************
#### def __\__init__\__(self, path: str):


#### def __load__(self, create_if_not_found: bool=False) -> dict:


#### def __save__(self, content: dict):


## class __Convert__
****************************************

### __methods__
****************************************
#### def __str2bool__(value: str) -> bool:


## class __Event__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self):


#### def __raise_event__(self, *args, **kwargs):


#### def __subscribe__(self, handler: <built-in function callable>):


#### def __unsubscribe__(self, handler: <built-in function callable>):


## class __LinkedObservableField__
****************************************

### __descriptors__
****************************************
#### __field_changed_event__

#### __value__

### __methods__
****************************************
#### def __\__init__\__(self, model: dict, key: str):


## class __LinkedObservableList__
****************************************

### __descriptors__
****************************************
#### __list_changed_event__

#### __list_reordered_event__

### __methods__
****************************************
#### def __\__add__\__(self, other):


#### def __\__contains__\__(self, item):


#### def __\__delitem__\__(self, i):


#### def __\__eq__\__(self, other):


#### def __\__ge__\__(self, other):


#### def __\__getitem__\__(self, i):


#### def __\__gt__\__(self, other):


#### def __\__iadd__\__(self, other):


#### def __\__imul__\__(self, n):


#### def __\__init__\__(self, model_list: list, pack: <built-in function callable>, unpack: <built-in function callable>):


#### def __\__iter__\__(self):


#### def __\__le__\__(self, other):


#### def __\__len__\__(self):


#### def __\__lt__\__(self, other):


#### def __\__mul__\__(self, n):


#### def __\__ne__\__(self, other):


#### def __\__radd__\__(self, other):


#### def __\__repr__\__(self):


#### def __\__reversed__\__(self):


#### def __\__rmul__\__ = __mul__(self, n):


#### def __\__setitem__\__(self, i, item):


#### def __\__subclasshook__\__(cls, C):


#### def __append__(self, item):


#### def __clear__(self):


#### def __copy__(self):


#### def __count__(self, item):


#### def __extend__(self, other):


#### def __index__(self, item, *args):


#### def __insert__(self, i, item):


#### def __pop__(self, i=-1):


#### def __remove__(self, item):


#### def __resume_events__(self):


#### def __reverse__(self):


#### def __sort__(self, *args, **kwds):


#### def __suspend_events__(self):


## class __Math__
****************************************

### __methods__
****************************************
#### def __float_equal__(float_a: float, float_b: float) -> bool:


#### def __point_equal__(point_a: tuple, point_b: tuple) -> bool:


## class __ObservableCommand__
****************************************

### __descriptors__
****************************************
#### __can_execute_changed_event__

### __methods__
****************************************
#### def __\__init__\__(self, execute: <built-in function callable>, can_execute: <built-in function callable>=None, dependant_observables: list=None):


#### def __can_execute__(self):


#### def __execute__(self):


## class __ObservableField__
****************************************

### __descriptors__
****************************************
#### __field_changed_event__

#### __value__

### __methods__
****************************************
#### def __\__init__\__(self, default_value=None):


## class __ObservableList__
****************************************

### __descriptors__
****************************************
#### __list_changed_event__

#### __list_reordered_event__

### __methods__
****************************************
#### def __\__add__\__(self, other):


#### def __\__contains__\__(self, item):


#### def __\__delitem__\__(self, i):


#### def __\__eq__\__(self, other):


#### def __\__ge__\__(self, other):


#### def __\__getitem__\__(self, i):


#### def __\__gt__\__(self, other):


#### def __\__iadd__\__(self, other):


#### def __\__imul__\__(self, n):


#### def __\__init__\__(self, default_list=None):


#### def __\__iter__\__(self):


#### def __\__le__\__(self, other):


#### def __\__len__\__(self):


#### def __\__lt__\__(self, other):


#### def __\__mul__\__(self, n):


#### def __\__ne__\__(self, other):


#### def __\__radd__\__(self, other):


#### def __\__repr__\__(self):


#### def __\__reversed__\__(self):


#### def __\__rmul__\__ = __mul__(self, n):


#### def __\__setitem__\__(self, i, item):


#### def __\__subclasshook__\__(cls, C):


#### def __append__(self, item):


#### def __clear__(self):


#### def __copy__(self):


#### def __count__(self, item):


#### def __extend__(self, other):


#### def __index__(self, item, *args):


#### def __insert__(self, i, item):


#### def __pop__(self, i=-1):


#### def __remove__(self, item):


#### def __resume_events__(self):


#### def __reverse__(self):


#### def __sort__(self, *args, **kwds):


#### def __suspend_events__(self):


## class __ObservableMethod__
****************************************

### __descriptors__
****************************************
#### __method_changed_event__

### __methods__
****************************************
#### def __\__init__\__(self, method: <built-in function callable>, dependant_observables: list=None):


#### def __apply__(self, *args):


## class __SingletonMeta__
****************************************

### __methods__
****************************************
#### def __\__call__\__(cls, *args):


#### def __\__delattr__\__(...):

x.__delattr__('name') <==> del x.name

#### def __\__dir__\__(...):

__dir__() -> list
specialized __dir__ implementation for types

#### def __\__getattribute__\__(...):

x.__getattribute__('name') <==> x.name

#### def __\__init__\__(...):

x.__init__(...) initializes x; see help(type(x)) for signature

#### def __\__instancecheck__\__(...):

__instancecheck__() -> bool
check if an object is an instance

#### def __\__prepare__\__(...):

__prepare__() -> dict
used to create the namespace for the class statement

#### def __\__repr__\__(...):

x.__repr__() <==> repr(x)

#### def __\__setattr__\__(...):

x.__setattr__('name', value) <==> x.name = value

#### def __\__sizeof__\__(...):

__sizeof__() -> int
return memory consumption of the type object

#### def __\__subclasscheck__\__(...):

__subclasscheck__() -> bool
check if a class is a subclass

#### def __\__subclasses__\__(...):

__subclasses__() -> list of immediate subclasses

#### def __mro__(...):

mro() -> list
return a type's method resolution order

## class __VSException__
****************************************

### __descriptors__
****************************************
#### __args__

### __methods__
****************************************
#### def __\__delattr__\__(...):

x.__delattr__('name') <==> del x.name

#### def __\__getattribute__\__(...):

x.__getattribute__('name') <==> x.name

#### def __\__init__\__(self, function: str):


#### def __\__reduce__\__(...):


#### def __\__repr__\__(...):

x.__repr__() <==> repr(x)

#### def __\__setattr__\__(...):

x.__setattr__('name', value) <==> x.name = value

#### def __\__setstate__\__(...):


#### def __\__str__\__(...):

x.__str__() <==> str(x)

#### def __with_traceback__(...):

Exception.with_traceback(tb) --
set self.__traceback__ to tb and return self.

## class __ViewModelList__
****************************************

### __descriptors__
****************************************
#### __add_item__

#### __items__

#### __new_item__

#### __selected_items__

### __methods__
****************************************
#### def __\__init__\__(self, model_list: list, abstract_view_model: <built-in function callable>, create_new_model: <built-in function callable>, can_add_new_model: <built-in function callable>=None, can_add_dependent_property_observables: set={}):

# noinspection PyDefaultArgument

## class __XmlDict__
****************************************

### __methods__
****************************************
#### def __get_element_keys__(element: dict) -> set:


#### def __get_elements__(element: dict) -> dict:


## class __XmlFileDefaults__
****************************************
Decorator to specify default values for items, so they can be applied if no value is present.


### __methods__
****************************************
#### def __\__call__\__(self, cls):


#### def __\__init__\__(self, defaults: dict):


## class __XmlFileLists__
****************************************
Decorator to correct the contents of an xml file, so that we got actual lists where we expect them.
Else, xmltodict will set different types for it depending on how many times it appears in the file.


### __methods__
****************************************
#### def __\__call__\__(self, cls):


#### def __\__init__\__(self, lists: set):


## class __XmlFileVersioning__
****************************************
Decorator to facilitate xml file versioning and to convert to the latest version if needed.


### __methods__
****************************************
#### def __\__call__\__(self, cls):


#### def __\__init__\__(self, converters: dict):

:type converters: dict {int: callable}, which represents version number and converter from previous version.

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\utility.py

