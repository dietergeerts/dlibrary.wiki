# <small>dlibrary.document.</small>Record  
  
> **Class to represent a record instance, aka attached record.**  
  
## Base classes  
  
- **[AbstractKeyedObject](..\2017-API-dlibrary.document.AbstractKeyedObject)** <small>Base class for all objects, which will hold the identifiers for a VW object: handle and/or name.</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, handle: vs.Handle, object_handle: vs.Handle)  
  
  
  
  
## Properties  
  
- <small>(get)</small> **fields** `->` 'OrderedDict[str, RecordField]'   
- <small>(get)</small> **handle** `->` vs.Handle   
- <small>(get)</small> **name** `->` str   
- <small>(get)</small> **parametric** `->` bool   
  
## Methods  
  
**\_\_eq\_\_**(self, other)  
  
> Two objects are the same if they are from the same type and both have the same handle.
> The handle is what Vectorworks sees as the primary key for an object (which is session based!)  
  
**\_\_hash\_\_**(self)  
  
> We need to override this, as we have custom object equality implemented!
> The Handle class isn't hashable, so we'll use the string representation instead.  
  
**\_\_ne\_\_**(self, other)  
  
  
  
**get\_field**(self, index: int) `->` dlibrary.document.RecordField  
  
> Get the field based on it's index, 1-n based.  
  
  
