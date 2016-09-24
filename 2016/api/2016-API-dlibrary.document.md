# **MODULE dlibrary.document**  
  
Used for all document related stuff, like units, layers, resources, ....  
  
# CLASSES  
  
builtins.object  
........[AbstractResourceList](#markdown-header-abstractresourcelist)(builtins.object)  
................[RecordDefinitionResourceList](#markdown-header-recorddefinitionresourcelist)(AbstractResourceList)  
................[SymbolDefinitionResourceList](#markdown-header-symboldefinitionresourcelist)(AbstractResourceList)  
........[DataFieldTypeEnum](#markdown-header-datafieldtypeenum)(builtins.object)  
........[DefinitionTypeEnum](#markdown-header-definitiontypeenum)(builtins.object)  
........[IAttributes](#markdown-header-iattributes)(builtins.object)  
................[IClazzAttributes](#markdown-header-iclazzattributes)(IAttributes)  
........................[Clazz](#markdown-header-clazz)(dlibrary.object_base.AbstractKeyedObject, IClazzAttributes)  
................[IDocumentAttributes](#markdown-header-idocumentattributes)(IAttributes)  
........................[Document](#markdown-header-document)(IDocumentAttributes)  
........[IRecords](#markdown-header-irecords)(builtins.object)  
........[Layer](#markdown-header-layer)(builtins.object)  
................[DesignLayer](#markdown-header-designlayer)(Layer)  
................[SheetLayer](#markdown-header-sheetlayer)(Layer)  
........[PatternFillEnum](#markdown-header-patternfillenum)(builtins.object)  
........[PioFieldTypeEnum](#markdown-header-piofieldtypeenum)(builtins.object)  
........[RecordField](#markdown-header-recordfield)(builtins.object)  
........[ResourceFolder](#markdown-header-resourcefolder)(builtins.object)  
........[ResourceLocation](#markdown-header-resourcelocation)(builtins.object)  
........[Units](#markdown-header-units)(builtins.object)  
dlibrary.object_base.AbstractKeyedObject(builtins.object)  
........[AbstractResource](#markdown-header-abstractresource)(dlibrary.object_base.AbstractKeyedObject)  
................[RecordDefinition](#markdown-header-recorddefinition)(AbstractResource)  
................[SymbolDefinition](#markdown-header-symboldefinition)(AbstractResource, IRecords)  
........[AbstractVectorFill](#markdown-header-abstractvectorfill)(dlibrary.object_base.AbstractKeyedObject)  
................[GradientVectorFill](#markdown-header-gradientvectorfill)(AbstractVectorFill)  
................[HatchVectorFill](#markdown-header-hatchvectorfill)(AbstractVectorFill)  
................[ImageVectorFill](#markdown-header-imagevectorfill)(AbstractVectorFill)  
................[TileVectorFill](#markdown-header-tilevectorfill)(AbstractVectorFill)  
........[AbstractVectorLine](#markdown-header-abstractvectorline)(dlibrary.object_base.AbstractKeyedObject)  
................[LineStyle](#markdown-header-linestyle)(AbstractVectorLine)  
........[Clazz](#markdown-header-clazz)(dlibrary.object_base.AbstractKeyedObject, IClazzAttributes)  
........[Record](#markdown-header-record)(dlibrary.object_base.AbstractKeyedObject)  
  
--------------------------------------------------------------------------------
  
## class **AbstractResource**(dlibrary.object_base.AbstractKeyedObject)  
  
Class to represent a document resource.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name, name: str='')  
  
> OBSOLETE name parameter. Will be removed and is now optional.  
> :type handle\_or\_name: vs.Handle | str  
  
  
  
### **create\_placeholder**(name: str)  
  
  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractResourceList**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, resource_type: int, abstract_resource: <built-in function callable>, location: int=0, folder: int=0, path: str='')  
  
> :type location: ResourceLocation  
> :type folder: ResourceFolder  
  
  
  
### **get\_abstract\_resource\_clazz**(self) -> <built-in function callable>  
  
  
  
  
  
### **get\_resource**(self, name: str) -> AbstractResource  
  
  
  
  
### **id** `GET` ``  
  
  
  
### **is\_resource\_in\_document**(self, name: str) -> bool  
  
  
  
  
  
### **is\_resource\_in\_list**(self, name: str) -> bool  
  
  
  
  
### **names** `GET` ``  
  
  
  
### **remove\_resource**(self, name: str)  
  
  
  
  
### **type** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractVectorFill**(dlibrary.object_base.AbstractKeyedObject)  
  
Abstract base class for vector fills = fill resources.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractVectorLine**(dlibrary.object_base.AbstractKeyedObject)  
  
Abstract base class for vector lines = line resources.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **Clazz**(dlibrary.object_base.AbstractKeyedObject, IClazzAttributes)  
  
Class for working with class definitions.  
  
### \> dlibrary.object_base.AbstractKeyedObject > IClazzAttributes > IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
  
### **create**(name: str)  
  
> Creates a new class with the given name.  
> :rtype: Clazz  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
  
### **get\_or\_create**(name: str)  
  
> Gets the class, creates if not found.  
> :rtype: Clazz  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **DataFieldTypeEnum**(builtins.object)  
  
Holds all data field type constants. There are for data records and worksheets, not for PIO field types.  
  
- **BOOLEAN** = 2  
- **INTEGER** = 1  
- **NUMBER\_ANGLE** = 10  
- **NUMBER\_DATETIME** = 11  
- **NUMBER\_DECIMAL** = 5  
- **NUMBER\_DIMENSION** = 9  
- **NUMBER\_DIMENSION\_AREA** = 14  
- **NUMBER\_DIMENSION\_VOLUME** = 15  
- **NUMBER\_FRACTIONAL** = 8  
- **NUMBER\_GENERAL** = 3  
- **NUMBER\_PERCENTAGE** = 6  
- **NUMBER\_SCIENTIFIC** = 7  
- **TEXT** = 4  
--------------------------------------------------------------------------------
  
## class **DefinitionTypeEnum**(builtins.object)  
  
SYMBOL\_DEFINITION is OBSOLETE. Use ObjectTypeEnum from object\_base!  
  
- **RECORD\_DEFINITION** = 47  
- **SYMBOL\_DEFINITION** = 16  
--------------------------------------------------------------------------------
  
## class **DesignLayer**(Layer)  
  
  
  
### \> Layer > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **description** `GET` ``  
  
  
### **drawing\_area** `GET` ``  
  
  
  
### **get**(layer_handle)  
  
  
  
  
### **name** `GET` `For a sheet layer, VW calls this the number!`  
  
  
### **scale** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **Document**(IDocumentAttributes)  
  
  
Class to represent the active document.
Python scripts are always executed in context of the currently active document, that's why this is a singleton.  
  
### \> IDocumentAttributes > IAttributes > builtins.object  
### **design\_layers** `GET` `:rtype: set(DesignLayer)`  
  
  
### **filename** `GET` ``  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **layers** `GET` `:rtype: set(Layer)`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
### **saved** `GET` ``  
  
  
### **sheet\_layers** `GET` `:rtype: set(SheetLayer)`  
  
  
### **text\_size** `GET/SET` `Text size in points
:rtype: float`  
  
  
--------------------------------------------------------------------------------
  
## class **GradientVectorFill**(AbstractVectorFill)  
  
  
  
### \> AbstractVectorFill > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **HatchVectorFill**(AbstractVectorFill)  
  
  
  
### \> AbstractVectorFill > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **IAttributes**(builtins.object)  
  
Abstract interface for handling attributes.  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
--------------------------------------------------------------------------------
  
## class **IClazzAttributes**(IAttributes)  
  
Interface for handling class attributes.  
  
### \> IAttributes > builtins.object  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
--------------------------------------------------------------------------------
  
## class **IDocumentAttributes**(IAttributes)  
  
Interface for handling document attributes.  
  
### \> IAttributes > builtins.object  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
--------------------------------------------------------------------------------
  
## class **IRecords**(builtins.object)  
  
Interface that handles attached records.  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
--------------------------------------------------------------------------------
  
## class **ImageVectorFill**(AbstractVectorFill)  
  
  
  
### \> AbstractVectorFill > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **Layer**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **description** `GET` ``  
  
  
### **drawing\_area** `GET` ``  
  
  
  
### **get**(layer_handle)  
  
  
  
  
### **name** `GET` `For a sheet layer, VW calls this the number!`  
  
  
--------------------------------------------------------------------------------
  
## class **LineStyle**(AbstractVectorLine)  
  
  
  
### \> AbstractVectorLine > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **PatternFillEnum**(builtins.object)  
  
  
Holds the most important pattern fill indices in a human readable name.
These are No fill, background color fill and foreground color fill. It is recommended to not use any other fills
anymore, as there are several issues with them, especially with printing.  
  
- **BACKGROUND\_COLOR** = 1  
- **FOREGROUND\_COLOR** = 2  
- **NONE** = 0  
--------------------------------------------------------------------------------
  
## class **PioFieldTypeEnum**(builtins.object)  
  
Holds all data field type constants for PIO fields.  
  
- **BOOLEAN** = 2  
- **INTEGER** = 1  
- **REAL** = 3  
- **REAL\_DIMENSION** = 7  
- **REAL\_X\_COORDINATE** = 10  
- **REAL\_Y\_COORDINATE** = 11  
- **TEXT** = 4  
- **TEXT\_CLASS\_POPUP** = 18  
- **TEXT\_POPUP** = 8  
- **TEXT\_RADIO\_BUTTON** = 9  
- **TEXT\_STATIC** = 14  
--------------------------------------------------------------------------------
  
## class **Record**(dlibrary.object_base.AbstractKeyedObject)  
  
Class to represent a record instance, aka attached record.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle, object_handle: vs.Handle)  
  
  
  
  
### **fields** `GET` `:rtype: OrderedDict[str, RecordField]`  
  
  
  
### **get\_field**(self, index: int) -> RecordField  
  
> Get the field based on it's index, 1-n based.  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **parametric** `GET` `:rtype: bool`  
  
  
--------------------------------------------------------------------------------
  
## class **RecordDefinition**(AbstractResource)  
  
Class to represent a record definition.  
  
### \> AbstractResource > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name, name: str='')  
  
> OBSOLETE name parameter. Will be removed and is now made optional.  
> :type handle\_or\_name: vs.Handle | str  
  
  
  
### **create\_placeholder**(name: str)  
  
  
  
  
### **fields** `GET` ``  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **RecordDefinitionResourceList**(AbstractResourceList)  
  
  
  
### \> AbstractResourceList > builtins.object  
  
### **\_\_init\_\_**(self, location: int=0, folder: int=0, path: str='')  
  
> :type location: ResourceLocation  
> :type folder: ResourceFolder  
  
  
  
### **get\_abstract\_resource\_clazz**(self) -> <built-in function callable>  
  
  
  
  
  
### **get\_resource**(self, name: str) -> AbstractResource  
  
  
  
  
### **id** `GET` ``  
  
  
  
### **is\_resource\_in\_document**(self, name: str) -> bool  
  
  
  
  
  
### **is\_resource\_in\_list**(self, name: str) -> bool  
  
  
  
  
### **names** `GET` ``  
  
  
  
### **remove\_resource**(self, name: str)  
  
  
  
  
### **type** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **RecordField**(builtins.object)  
  
Class to handle record instance fields.  
  
  
### **\_\_init\_\_**(self, record_handle: vs.Handle, index: int, record_name: str, object_handle: vs.Handle, parametric: bool)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **type** `GET` `:rtype: DataFieldTypeEnum | PioFieldTypeEnum`  
  
  
### **value** `GET/SET` `:rtype: str | int | bool | float`  
  
  
--------------------------------------------------------------------------------
  
## class **ResourceFolder**(builtins.object)  
  
"Constants for all possible application resource folders.  
  
- **DEFAULTS** = 14  
- **NONE** = 0  
--------------------------------------------------------------------------------
  
## class **ResourceLocation**(builtins.object)  
  
"Constants that reflect where to get the asked resources from.  
  
- **APP** = -1  
- **DOC** = 0  
- **DOC\_APP** = 1  
--------------------------------------------------------------------------------
  
## class **SheetLayer**(Layer)  
  
  
  
### \> Layer > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **description** `GET` ``  
  
  
### **drawing\_area** `GET` ``  
  
  
  
### **get**(layer_handle)  
  
  
  
  
### **name** `GET` `For a sheet layer, VW calls this the number!`  
  
  
### **title** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **SymbolDefinition**(AbstractResource, IRecords)  
  
Class to represent a symbol definition.  
  
### \> AbstractResource > dlibrary.object_base.AbstractKeyedObject > IRecords > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name, name: str='')  
  
> OBSOLETE name parameter. This will be removed and is now optional.  
> :type handle: vs.Handle | str  
  
  
  
### **create\_placeholder**(name: str)  
  
  
  
  
  
### **get\_by\_name**(name: str)  
  
> OBSOLETE. Use ObjectRepository().get(handle\_or\_name) from object\_base instead.  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
  
### **place\_symbol**(self, insertion_point: tuple, rotation: float)  
  
> OBSOLETE, use Symbol.create instead!  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
--------------------------------------------------------------------------------
  
## class **SymbolDefinitionResourceList**(AbstractResourceList)  
  
  
  
### \> AbstractResourceList > builtins.object  
  
### **\_\_init\_\_**(self, location: int=0, folder: int=0, path: str='')  
  
> :type location: ResourceLocation  
> :type folder: ResourceFolder  
  
  
  
### **get\_abstract\_resource\_clazz**(self) -> <built-in function callable>  
  
  
  
  
  
### **get\_resource**(self, name: str) -> AbstractResource  
  
  
  
  
### **id** `GET` ``  
  
  
  
### **is\_resource\_in\_document**(self, name: str) -> bool  
  
  
  
  
  
### **is\_resource\_in\_list**(self, name: str) -> bool  
  
  
  
  
### **names** `GET` ``  
  
  
  
### **remove\_resource**(self, name: str)  
  
  
  
  
### **type** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **TileVectorFill**(AbstractVectorFill)  
  
  
  
### \> AbstractVectorFill > dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **Units**(builtins.object)  
  
  
  
### **length\_precision** `GET` `:rtype: int`  
  
  
  
### **resolve\_length\_units**(dimension)  
  
> Will return the same, but length unit strings will be transformed to floats.  
> For a float or str dimension, this will return a float.  
> For a tuple, which would be a point, this will return a tuple of floats.  
>   
> :type dimension: float | str | tuple  
> :rtype: float | tuple  
  
  
  
### **to\_area\_string**(araa_in_area_units: float, with_unit_mark: bool=False) -> str  
  
  
  
  
  
### **to\_area\_units**(area_in_square_inches: float) -> float  
  
  
  
  
  
### **to\_cubic\_inches**(volume_in_volume_units: float) -> float  
  
  
  
  
  
### **to\_inches**(length_in_length_units_or_str: float) -> float  
  
> :type length\_in\_length\_units\_or\_str: float || str  
  
  
  
### **to\_length\_string**(length_in_length_units: float, with_unit_mark: bool=False) -> str  
  
  
  
  
  
### **to\_length\_units**(length_in_inches_or_str: float) -> float  
  
> :type length\_in\_inches\_or\_str: float || str  
  
  
  
### **to\_square\_inches**(area_in_area_units: float) -> float  
  
  
  
  
  
### **to\_volume\_string**(volume_in_volume_units: float, with_unit_mark: bool=False) -> str  
  
  
  
  
  
### **to\_volume\_units**(volume_in_cubic_inches: float) -> float  
  
  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\document.py  
  
