# <small>dlibrary.document.</small>Clazz  
  
> **Class for working with class definitions.**  
  
## Base classes  
  
- **[AbstractKeyedObject](..\2017-API-dlibrary.document.AbstractKeyedObject)** <small>Base class for all objects, which will hold the identifiers for a VW object: handle and/or name.</small>  
- **[IClazzAttributes](..\2017-API-dlibrary.document.IClazzAttributes)** <small>Interface for handling class attributes.</small>  
  
## Static methods  
  
**create**(name: str) `->` 'Clazz'  
  
> Creates a new class with the given name.  
  
**get\_or\_create**(name: str) `->` 'Clazz'  
  
> Gets the class, creates if not found.  
  
  
## Constructor  
  
**\_\_init\_\_**(self, handle_or_name: 'vs.Handle | str')  
  
  
  
  
## Properties  
  
- <small>(get/set)</small> **fill** `->` 'PatternFillEnum | T <= AbstractVectorFill'   
- <small>(get)</small> **handle** `->` vs.Handle   
- <small>(get/set)</small> **line** <small>-- ":rtype: PatternFillEnum | T <= AbstractVectorLine</small>  
- <small>(get)</small> **name** `->` str   
  
## Methods  
  
**\_\_eq\_\_**(self, other)  
  
> Two objects are the same if they are from the same type and both have the same handle.
> The handle is what Vectorworks sees as the primary key for an object (which is session based!)  
  
**\_\_hash\_\_**(self)  
  
> We need to override this, as we have custom object equality implemented!
> The Handle class isn't hashable, so we'll use the string representation instead.  
  
**\_\_ne\_\_**(self, other)  
  
  
  
  
