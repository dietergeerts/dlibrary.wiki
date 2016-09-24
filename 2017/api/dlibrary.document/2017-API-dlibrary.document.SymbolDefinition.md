# <small>dlibrary.document.</small>SymbolDefinition  
  
> **Class to represent a symbol definition.**  
  
## Base classes  
  
- **[AbstractResource](..\2017-API-dlibrary.document.AbstractResource)** <small>Class to represent a document resource.</small>  
- **[IRecords](..\2017-API-dlibrary.document.IRecords)** <small>Interface that handles attached records.</small>  
  
## Static methods  
  
**create\_placeholder**(name: str)  
  
  
  
**get\_by\_name**(name: str)  
  
> OBSOLETE. Use ObjectRepository().get(handle_or_name) from object_base instead.  
  
  
## Constructor  
  
**\_\_init\_\_**(self, handle_or_name: 'vs.Handle | str')  
  
  
  
  
## Properties  
  
- <small>(get)</small> **handle** `->` vs.Handle   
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
  
  
  
  
