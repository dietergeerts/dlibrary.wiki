# <small>dlibrary.document.</small>AbstractResourceList  
  
  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, resource_type: int, abstract_resource: <built-in function callable>, location: 'ResourceLocation'=0, folder: 'ResourceFolder'=0, path: str='')  
  
  
  
  
## Properties  
  
- <small>(get)</small> **id** `->` int   
- <small>(get)</small> **names** `->` dlibrary.utility.ObservableList   
- <small>(get)</small> **type** `->` int   
  
## Methods  
  
**get\_abstract\_resource\_clazz**(self) `->` <built-in function callable>  
  
  
  
**get\_resource**(self, name: str) `->` dlibrary.document.AbstractResource  
  
  
  
**is\_resource\_in\_document**(self, name: str) `->` bool  
  
  
  
**is\_resource\_in\_list**(self, name: str) `->` bool  
  
  
  
**remove\_resource**(self, name: str)  
  
  
  
  
