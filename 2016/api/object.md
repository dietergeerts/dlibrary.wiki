# **MODULE dlibrary.object**  
  
Used for all object related stuff, except for plug-in objects.  
  
# CLASSES  
  
builtins.object  
........[IObjectHandle](#markdown-header-iobjecthandle)(builtins.object)  
................[IObjectAttributes](#markdown-header-iobjectattributes)(IObjectHandle, dlibrary.document.IAttributes)  
........................[AbstractObject](#markdown-header-abstractobject)(dlibrary.object_base.AbstractKeyedObject, IObjectAttributes, IObjectRecords, IObjectOrder)  
................................[DrawnObject](#markdown-header-drawnobject)(AbstractObject)  
................................[Group](#markdown-header-group)(AbstractObject)  
................................[Line](#markdown-header-line)(AbstractObject)  
................................[Locus](#markdown-header-locus)(AbstractObject)  
................................[Polygon](#markdown-header-polygon)(AbstractObject)  
................................[Rectangle](#markdown-header-rectangle)(AbstractObject)  
................................[Symbol](#markdown-header-symbol)(AbstractObject)  
................................[Text](#markdown-header-text)(AbstractObject)  
................................[Viewport](#markdown-header-viewport)(AbstractObject)  
................[IObjectOrder](#markdown-header-iobjectorder)(IObjectHandle)  
........[IObjectRecords](#markdown-header-iobjectrecords)(builtins.object)  
........[SymbolScalingEnum](#markdown-header-symbolscalingenum)(builtins.object)  
........[TextHorizontalAlignmentEnum](#markdown-header-texthorizontalalignmentenum)(builtins.object)  
........[TextVerticalAlignmentEnum](#markdown-header-textverticalalignmentenum)(builtins.object)  
dlibrary.object_base.AbstractKeyedObject(builtins.object)  
........[AbstractObject](#markdown-header-abstractobject)(dlibrary.object_base.AbstractKeyedObject, IObjectAttributes, IObjectRecords, IObjectOrder)  
................[DrawnObject](#markdown-header-drawnobject)(AbstractObject)  
................[Group](#markdown-header-group)(AbstractObject)  
................[Line](#markdown-header-line)(AbstractObject)  
................[Locus](#markdown-header-locus)(AbstractObject)  
................[Polygon](#markdown-header-polygon)(AbstractObject)  
................[Rectangle](#markdown-header-rectangle)(AbstractObject)  
................[Symbol](#markdown-header-symbol)(AbstractObject)  
................[Text](#markdown-header-text)(AbstractObject)  
................[Viewport](#markdown-header-viewport)(AbstractObject)  
........[Attributes](#markdown-header-attributes)(dlibrary.object_base.AbstractKeyedObject)  
........[Record](#markdown-header-record)(dlibrary.object_base.AbstractKeyedObject)  
........[RecordField](#markdown-header-recordfield)(dlibrary.object_base.AbstractKeyedObject)  
  
--------------------------------------------------------------------------------
  
## class **AbstractObject**(dlibrary.object_base.AbstractKeyedObject, IObjectAttributes, IObjectRecords, IObjectOrder)  
  
  
  
### \> dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **Attributes**(dlibrary.object_base.AbstractKeyedObject)  
  
We will use the object handle to get/set the attributes for it.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **by\_clazz** `GET/SET` ``  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
--------------------------------------------------------------------------------
  
## class **DrawnObject**(AbstractObject)  
  
  
You can use this wrapper for objects that aren't yet in this library.
As the object repository will not always know all possible object types, due to the fact that we are still working
on DLibrary, and that Vectorworks can introduce new types, this class can be used for it's general properties.  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **Group**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(content_creator: <built-in function callable>)  
  
> :type content\_creator: () -> None  
> :rtype: Group  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **IObjectAttributes**(IObjectHandle, dlibrary.document.IAttributes)  
  
Interface that handles object attributes.  
  
### \> IObjectHandle > dlibrary.document.IAttributes > builtins.object  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
--------------------------------------------------------------------------------
  
## class **IObjectHandle**(builtins.object)  
  
Abstract interface to define the object handle field that all object interfaces need.  
  
  
--------------------------------------------------------------------------------
  
## class **IObjectOrder**(IObjectHandle)  
  
Interface that handles object stacking order.  
  
### \> IObjectHandle > builtins.object  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **IObjectRecords**(builtins.object)  
  
OBSOLETE, use dlibrary.document.IRecords instead.  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
--------------------------------------------------------------------------------
  
## class **Line**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **begin** `GET` ``  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(point1: tuple, point2: tuple)  
  
> :type point1: (float | str, float | str)  
> :type point2: (float | str, float | str)  
> :rtype: Line  
  
  
### **end** `GET` ``  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **Locus**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(origin: tuple)  
  
> :type origin: (float | str, float | str)  
> :rtype: Locus  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **Polygon**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(vertices: tuple, closed: bool=True)  
  
> :type vertices: tuple[tuple[x: float|str, y: float|str]]  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
--------------------------------------------------------------------------------
  
## class **Record**(dlibrary.object_base.AbstractKeyedObject)  
  
OBSOLETE, use dlibrary.document.Record instead.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle, object_handle: vs.Handle=None)  
  
> Use the object\_handle, as it will become mandatory in future versions!  
> Not using the object\_handle will make working with the record instance very limited!  
  
  
### **fields** `GET` `:rtype: OrderedDict[str, RecordField]`  
  
  
  
### **get\_field**(self, index: int) -> RecordField  
  
> Get the field based on it's index, 1-n based.  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **parametric** `GET` `:rtype: bool`  
  
  
--------------------------------------------------------------------------------
  
## class **RecordField**(dlibrary.object_base.AbstractKeyedObject)  
  
OBSOLETE, use dlibrary.document.RecordField instead.  
  
### \> dlibrary.object_base.AbstractKeyedObject > builtins.object  
  
### **\_\_init\_\_**(self, record_handle: vs.Handle, index: int, record_name: str=None, object_handle: vs.Handle=None, parametric: bool=False)  
  
> Use the record\_name, object\_handle and parametric, as they will become mandatory in future versions!  
> Not using them will render most things in this class useless!  
  
  
### **handle** `GET` `:rtype: vs.Handle OBSOLETE!`  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **type** `GET` `:rtype: DataFieldTypeEnum | PioFieldTypeEnum`  
  
  
### **value** `GET/SET` `:rtype: str | int | bool | float`  
  
  
--------------------------------------------------------------------------------
  
## class **Rectangle**(AbstractObject)  
  
Class that represents a rectangle object.  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **center** `GET` `:rtype: (float, float)`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(origin: tuple, direction: tuple, width, height)  
  
> :type origin: (float | str, float | str)  
> :type direction: (float | str, float | str)  
> :type width: float | str  
> :type height: float | str  
> :rtype: Rectangle  
  
  
  
### **create\_by\_diagonal**(top_left: tuple, bottom_right: tuple)  
  
> :type top\_left: (float | str, float | str)  
> :type bottom\_right: (float | str, float | str)  
> :rtype: Rectangle  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **height** `GET/SET` `:rtype: float`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
### **width** `GET/SET` `:rtype: float`  
  
  
--------------------------------------------------------------------------------
  
## class **Symbol**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(definition: dlibrary.document.SymbolDefinition, insertion_point: tuple, rotation: float)  
  
> :type insertion\_point: (float | str, float | str)  
> :rtype: Symbol  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
### **scale\_x** `GET/SET` `:rtype: float`  
  
  
### **scale\_y** `GET/SET` `:rtype: float`  
  
  
### **scale\_z** `GET/SET` `:rtype: float`  
  
  
### **scaling** `GET/SET` `:rtype: SymbolScalingEnum`  
  
  
--------------------------------------------------------------------------------
  
## class **SymbolScalingEnum**(builtins.object)  
  
Holds all possible scaling options for symbol instances.  
  
- **ASYMMETRIC** = 3  
- **NONE** = 1  
- **SYMMETRIC** = 2  
--------------------------------------------------------------------------------
  
## class **Text**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle_or_name)  
  
> :type handle\_or\_name: vs.Handle | str  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
  
### **create**(text: str, origin: tuple, horizontal_alignment: int=None, vertical_alignment: int=None)  
  
> :type origin: (float | str, float | str)  
> :type horizontal\_alignment: TextHorizontalAlignmentEnum  
> :type vertical\_alignment: TextVerticalAlignmentEnum  
> :rtype: Text  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **horizontal\_alignment** `GET/SET` `:rtype: TextHorizontalAlignmentEnum`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
### **vertical\_alignment** `GET/SET` `:rtype: TextVerticalAlignmentEnum`  
  
  
--------------------------------------------------------------------------------
  
## class **TextHorizontalAlignmentEnum**(builtins.object)  
  
  
  
- **CENTER** = 2  
- **JUSTIFY** = 4  
- **LEFT** = 1  
- **RIGHT** = 3  
--------------------------------------------------------------------------------
  
## class **TextVerticalAlignmentEnum**(builtins.object)  
  
  
  
- **BOTTOM** = 5  
- **BOTTOM\_BASELINE** = 4  
- **CENTER** = 3  
- **TOP** = 1  
- **TOP\_BASELINE** = 2  
--------------------------------------------------------------------------------
  
## class **Viewport**(AbstractObject)  
  
  
  
### \> AbstractObject > dlibrary.object_base.AbstractKeyedObject > IObjectAttributes > IObjectRecords > IObjectOrder > IObjectHandle > dlibrary.document.IAttributes > builtins.object  
  
### **\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
### **attributes** `GET` ``  
  
  
### **bb\_bottom** `GET` `:rtype: float`  
  
  
### **bb\_height** `GET` `:rtype: float`  
  
  
### **bb\_left** `GET` `:rtype: float`  
  
  
### **bb\_right** `GET` `:rtype: float`  
  
  
### **bb\_top** `GET` `:rtype: float`  
  
  
### **bb\_width** `GET` `:rtype: float`  
  
  
### **clazz** `GET/SET` ``  
  
  
### **fill** `GET/SET` `:rtype: PatternFillEnum | T <= AbstractVectorFill`  
  
  
### **handle** `GET` `:rtype: vs.Handle`  
  
  
### **layer** `GET` ``  
  
  
### **line** `GET/SET` `":rtype: PatternFillEnum | T <= AbstractVectorLine`  
  
  
  
### **move**(self, delta_x: float, delta_y: float)  
  
  
  
  
  
### **move\_backward**(self, count: int=1)  
  
  
  
  
  
### **move\_forward**(self, count: int=1)  
  
  
  
  
  
### **move\_to\_back**(self)  
  
  
  
  
  
### **move\_to\_front**(self)  
  
  
  
  
### **name** `GET` `:rtype: str`  
  
  
### **records** `GET` `:rtype: dict[str, Record]`  
  
  
  
### **reset**(self)  
  
  
  
  
  
### **rotate**(self, angle: float, origin: tuple=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
> :type origin: (float, float)  
  
  
### **scale** `GET` ``  
  
  
### **title** `GET` ``  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\object.py  
  
