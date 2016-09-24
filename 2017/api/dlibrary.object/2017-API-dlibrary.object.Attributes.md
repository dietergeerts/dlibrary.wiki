# <small>dlibrary.object.</small>Attributes  
  
> **We will use the object handle to get/set the attributes for it.**  
  
## Base classes  
  
- **[AbstractKeyedObject](..\2017-API-dlibrary.object.AbstractKeyedObject)** <small>Base class for all objects, which will hold the identifiers for a VW object: handle and/or name.</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, handle: vs.Handle)  
  
  
  
  
## Properties  
  
- <small>(get/set)</small> **by\_clazz**   
- <small>(get)</small> **handle** `->` vs.Handle   
- <small>(get)</small> **name** `->` str   
  
## Methods  
  
**\_\_eq\_\_**(self, other)  
  
> Two objects are the same if they are from the same type and both have the same handle.
> The handle is what Vectorworks sees as the primary key for an object (which is session based!)  
  
**\_\_hash\_\_**(self)  
  
> We need to override this, as we have custom object equality implemented!
> The Handle class isn't hashable, so we'll use the string representation instead.  
  
**\_\_ne\_\_**(self, other)  
  
  
  
  
