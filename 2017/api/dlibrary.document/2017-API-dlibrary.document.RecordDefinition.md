# <small>dlibrary.document.</small>RecordDefinition  
  
> **Class to represent a record definition.**  
  
## Base classes  
  
- **[AbstractResource](..\2017-API-dlibrary.document.AbstractResource)** <small>Class to represent a document resource.</small>  
  
## Static methods  
  
**create\_placeholder**(name: str)  
  
  
  
  
## Constructor  
  
**\_\_init\_\_**(self, handle_or_name: 'vs.Handle | str')  
  
  
  
  
## Properties  
  
- <small>(get)</small> **fields** `->` dlibrary.utility.ObservableList   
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
  
  
  
  
