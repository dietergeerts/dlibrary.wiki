# <small>dlibrary.criteria.</small>Criteria  
  
> **Class to build up criteria and get stuff out of it.**
> 
> **Though fluid interfaces aren't a best practice in Python, we did choose for it in this class because the usage case**
> **for criteria is building them to get something in return, so a fluid interface is more readable and shorter in code.**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constructor  
  
**\_\_init\_\_**(self)  
  
  
  
  
## Methods  
  
**get**(self) `->` 'set(AbstractKeyedObject)'  
  
> Get all objects that meet the criteria set.  
  
**has\_record**(self, record: dlibrary.document.RecordDefinition) `->` 'Criteria'  
  
  
  
**in\_objects**(self) `->` 'Criteria'  
  
  
  
**in\_symbols**(self) `->` 'Criteria'  
  
  
  
**is\_viewport**(self) `->` 'Criteria'  
  
  
  
**on\_layer**(self, layer: dlibrary.document.Layer) `->` 'Criteria'  
  
  
  
  
