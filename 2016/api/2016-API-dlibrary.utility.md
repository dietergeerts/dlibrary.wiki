# **MODULE dlibrary.utility**  
  
Used for all other, utility, stuff that can't be placed in one of the other modules.  
  
# CLASSES  
  
builtins.BaseException(builtins.object)  
........[VSException](#markdown-header-vsexception)(builtins.BaseException)  
builtins.object  
........[AbstractObservableWithDependencies](#markdown-header-abstractobservablewithdependencies)(builtins.object)  
................[ObservableCommand](#markdown-header-observablecommand)(AbstractObservableWithDependencies)  
................[ObservableMethod](#markdown-header-observablemethod)(AbstractObservableWithDependencies)  
........[AbstractPropertyClassDecorator](#markdown-header-abstractpropertyclassdecorator)(builtins.object)  
........[AbstractViewModel](#markdown-header-abstractviewmodel)(builtins.object)  
........[AbstractXmlFile](#markdown-header-abstractxmlfile)(builtins.object)  
........[Convert](#markdown-header-convert)(builtins.object)  
........[Event](#markdown-header-event)(builtins.object)  
........[If](#markdown-header-if)(builtins.object)  
........[Math](#markdown-header-math)(builtins.object)  
........[ObservableField](#markdown-header-observablefield)(builtins.object)  
................[LinkedObservableField](#markdown-header-linkedobservablefield)(ObservableField)  
........[ViewModelList](#markdown-header-viewmodellist)(builtins.object)  
........[XmlDict](#markdown-header-xmldict)(builtins.object)  
........[XmlFileDefaults](#markdown-header-xmlfiledefaults)(builtins.object)  
........[XmlFileLists](#markdown-header-xmlfilelists)(builtins.object)  
........[XmlFileVersioning](#markdown-header-xmlfileversioning)(builtins.object)  
builtins.type(builtins.object)  
........[SingletonMeta](#markdown-header-singletonmeta)(builtins.type)  
................[SingletonABCMeta](#markdown-header-singletonabcmeta)(SingletonMeta, abc.ABCMeta)  
collections.UserList(collections.abc.MutableSequence)  
........[ObservableList](#markdown-header-observablelist)(collections.UserList)  
................[LinkedObservableList](#markdown-header-linkedobservablelist)(ObservableList)  
  
--------------------------------------------------------------------------------
  
## class **AbstractObservableWithDependencies**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, dependant_observables: list=None)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractPropertyClassDecorator**(builtins.object)  
  
Abstract base class for class decorators which adds a property to the class.  
  
  
### **\_\_init\_\_**(self, property_value)  
  
  
  
  
  
### **has\_decorator**(cls, obj: object) from abc.ABCMeta  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractViewModel**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, model: object)  
  
  
  
  
### **model** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractXmlFile**(builtins.object)  
  
  
Class used for setting up files with properties through decorators. This way, plugins can decide how their xml
files will behave by just setting the appropriate decorators, as these settings can be plugin version dependant.
Loading will correct xmltodict output, so we can expect always the same things:
    - If an element has nothing (empty), xmltodict gives back None, we prefer an empty dict.
    - If an element has only inner text, xmltodict gives back a str, we prefer a dict with #text.
So the contents will start with a dict and contains only dicts and lists down the road with no lists in lists!  
  
  
### **\_\_init\_\_**(self, path: str)  
  
  
  
  
  
### **load**(self, create_if_not_found: bool=False) -> dict  
  
  
  
  
### **path** `GET` ``  
  
  
  
### **save**(self, content: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Convert**(builtins.object)  
  
  
  
  
### **str2bool**(value: str) -> bool  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Event**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self)  
  
  
  
  
  
### **raise\_event**(self, *args, **kwargs)  
  
  
  
  
  
### **subscribe**(self, handler: <built-in function callable>)  
  
  
  
  
  
### **unsubscribe**(self, handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **If**(builtins.object)  
  
Decorator for conditionally apply the given decorator.  
  
  
### **\_\_init\_\_**(self, condition: bool, decorator: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **LinkedObservableField**(ObservableField)  
  
  
  
### \> ObservableField > builtins.object  
  
### **\_\_init\_\_**(self, model: dict, key: str)  
  
  
  
  
### **field\_changed\_event** `GET` ``  
  
  
### **value** `GET/SET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **LinkedObservableList**(ObservableList)  
  
  
  
### \> ObservableList > collections.UserList > collections.abc.MutableSequence > collections.abc.Sequence > collections.abc.Sized > collections.abc.Iterable > collections.abc.Container > builtins.object  
  
### **\_\_init\_\_**(self, model_list: list, pack: <built-in function callable>, unpack: <built-in function callable>)  
  
  
  
  
  
### **append**(self, item)  
  
  
  
  
  
### **clear**(self)  
  
  
  
  
  
### **copy**(self)  
  
  
  
  
  
### **count**(self, item)  
  
  
  
  
  
### **extend**(self, other)  
  
  
  
  
  
### **index**(self, item, *args)  
  
  
  
  
  
### **insert**(self, i, item)  
  
  
  
  
### **list\_changed\_event** `GET` ``  
  
  
### **list\_reordered\_event** `GET` ``  
  
  
  
### **pop**(self, i=-1)  
  
  
  
  
  
### **remove**(self, item)  
  
  
  
  
  
### **resume\_events**(self)  
  
  
  
  
  
### **reverse**(self)  
  
  
  
  
  
### **sort**(self, *args, **kwds)  
  
  
  
  
  
### **suspend\_events**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Math**(builtins.object)  
  
  
  
  
### **float\_equal**(float_a: float, float_b: float) -> bool  
  
  
  
  
  
### **point\_equal**(point_a: tuple, point_b: tuple) -> bool  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ObservableCommand**(AbstractObservableWithDependencies)  
  
  
  
### \> AbstractObservableWithDependencies > builtins.object  
  
### **\_\_init\_\_**(self, execute: <built-in function callable>, can_execute: <built-in function callable>=None, dependant_observables: list=None)  
  
  
  
  
  
### **can\_execute**(self)  
  
  
  
  
### **can\_execute\_changed\_event** `GET` ``  
  
  
  
### **execute**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ObservableField**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, default_value=None)  
  
  
  
  
### **field\_changed\_event** `GET` ``  
  
  
### **value** `GET/SET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **ObservableList**(collections.UserList)  
  
  
  
### \> collections.UserList > collections.abc.MutableSequence > collections.abc.Sequence > collections.abc.Sized > collections.abc.Iterable > collections.abc.Container > builtins.object  
  
### **\_\_init\_\_**(self, default_list=None)  
  
  
  
  
  
### **append**(self, item)  
  
  
  
  
  
### **clear**(self)  
  
  
  
  
  
### **copy**(self)  
  
  
  
  
  
### **count**(self, item)  
  
  
  
  
  
### **extend**(self, other)  
  
  
  
  
  
### **index**(self, item, *args)  
  
  
  
  
  
### **insert**(self, i, item)  
  
  
  
  
### **list\_changed\_event** `GET` ``  
  
  
### **list\_reordered\_event** `GET` ``  
  
  
  
### **pop**(self, i=-1)  
  
  
  
  
  
### **remove**(self, item)  
  
  
  
  
  
### **resume\_events**(self)  
  
  
  
  
  
### **reverse**(self)  
  
  
  
  
  
### **sort**(self, *args, **kwds)  
  
  
  
  
  
### **suspend\_events**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ObservableMethod**(AbstractObservableWithDependencies)  
  
  
  
### \> AbstractObservableWithDependencies > builtins.object  
  
### **\_\_init\_\_**(self, method: <built-in function callable>, dependant_observables: list=None)  
  
  
  
  
  
### **apply**(self, *args)  
  
  
  
  
### **method\_changed\_event** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **SingletonABCMeta**(SingletonMeta, abc.ABCMeta)  
  
For singletons that are derived from abstract classes.  
  
### \> SingletonMeta > abc.ABCMeta > builtins.type > builtins.object  
  
### **mro**(...)  
  
> mro() -> list  
> return a type's method resolution order  
  
  
  
### **register**(cls, subclass)  
  
> Register a virtual subclass of an ABC.  
>   
> Returns the subclass, to allow usage as a class decorator.  
  
  
--------------------------------------------------------------------------------
  
## class **SingletonMeta**(builtins.type)  
  
  
  
### \> builtins.type > builtins.object  
  
### **mro**(...)  
  
> mro() -> list  
> return a type's method resolution order  
  
  
--------------------------------------------------------------------------------
  
## class **VSException**(builtins.BaseException)  
  
  
  
### \> builtins.BaseException > builtins.object  
  
### **\_\_init\_\_**(self, function: str)  
  
  
  
  
**args**  
  
  
  
### **with\_traceback**(...)  
  
> Exception.with\_traceback(tb) --  
> set self.\_\_traceback\_\_ to tb and return self.  
  
  
--------------------------------------------------------------------------------
  
## class **ViewModelList**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, model_list: list, abstract_view_model: <built-in function callable>, create_new_model: <built-in function callable>, can_add_new_model: <built-in function callable>=None, can_add_dependent_property_observables: set={})  
  
> # noinspection PyDefaultArgument  
  
  
### **add\_item** `GET` ``  
  
  
### **items** `GET` ``  
  
  
### **new\_item** `GET` ``  
  
  
### **selected\_items** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **XmlDict**(builtins.object)  
  
  
  
  
### **get\_element\_keys**(element: dict) -> set  
  
  
  
  
  
### **get\_elements**(element: dict) -> dict  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **XmlFileDefaults**(builtins.object)  
  
Decorator to specify default values for items, so they can be applied if no value is present.  
  
  
### **\_\_init\_\_**(self, defaults: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **XmlFileLists**(builtins.object)  
  
  
Decorator to correct the contents of an xml file, so that we got actual lists where we expect them.
Else, xmltodict will set different types for it depending on how many times it appears in the file.  
  
  
### **\_\_init\_\_**(self, lists: set)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **XmlFileVersioning**(builtins.object)  
  
Decorator to facilitate xml file versioning and to convert to the latest version if needed.  
  
  
### **\_\_init\_\_**(self, converters: dict)  
  
> :type converters: dict {int: callable}, which represents version number and converter from previous version.  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\utility.py  
  
