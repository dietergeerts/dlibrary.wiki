# <small>dlibrary.object.</small>AbstractObject  
  
  
  
## Base classes  
  
- **[AbstractKeyedObject](..\dlibrary.object_base\AbstractKeyedObject.md)** <small>Base class for all objects, which will hold the identifiers for a VW object: handle and/or name.</small>  
- **[IObjectAttributes](..\dlibrary.object\IObjectAttributes.md)** <small>Interface that handles object attributes.</small>  
- **[IRecords](..\dlibrary.document\IRecords.md)** <small>Interface that handles attached records.</small>  
- **[IObjectOrder](..\dlibrary.object\IObjectOrder.md)** <small>Interface that handles object stacking order.</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, handle_or_name: 'vs.Handle | str')  
  
  
  
  
## Properties  
  
- <small>(get)</small> **attributes**   
- <small>(get)</small> **bb\_bottom** `->` float   
- <small>(get)</small> **bb\_height** `->` float   
- <small>(get)</small> **bb\_left** `->` float   
- <small>(get)</small> **bb\_right** `->` float   
- <small>(get)</small> **bb\_top** `->` float   
- <small>(get)</small> **bb\_width** `->` float   
- <small>(get/set)</small> **clazz** `->` dlibrary.document.Clazz   
- <small>(get/set)</small> **fill** `->` 'PatternFillEnum | T <= AbstractVectorFill'   
- <small>(get)</small> **handle** `->` vs.Handle   
- <small>(get)</small> **layer** `->` dlibrary.document.Layer   
- <small>(get/set)</small> **line** <small>-- ":rtype: PatternFillEnum | T <= AbstractVectorLine</small>  
- <small>(get)</small> **name** `->` str   
- <small>(get)</small> **records** `->` 'dict[str, Record]'   
  
## Methods  
  
**\_\_eq\_\_**(self, other)  
  
> Two objects are the same if they are from the same type and both have the same handle.
> The handle is what Vectorworks sees as the primary key for an object (which is session based!)  
  
**\_\_hash\_\_**(self)  
  
> We need to override this, as we have custom object equality implemented!
> The Handle class isn't hashable, so we'll use the string representation instead.  
  
**\_\_ne\_\_**(self, other)  
  
  
  
**move**(self, delta_x: float, delta_y: float)  
  
  
  
**move\_backward**(self, count: int=1)  
  
  
  
**move\_forward**(self, count: int=1)  
  
  
  
**move\_to\_back**(self)  
  
  
  
**move\_to\_front**(self)  
  
  
  
**reset**(self)  
  
  
  
**rotate**(self, angle: float, origin: '(float, float)'=None)  
  
> Will rotate the object around it's own center point, relative to the drawing, not the plug-in!  
  
  
