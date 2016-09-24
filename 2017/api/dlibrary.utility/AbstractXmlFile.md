# <small>dlibrary.utility.</small>AbstractXmlFile  
  
> **Class used for setting up files with properties through decorators. This way, plugins can decide how their xml**
> **files will behave by just setting the appropriate decorators, as these settings can be plugin version dependant.**
> **Loading will correct xmltodict output, so we can expect always the same things:**
> **- If an element has nothing (empty), xmltodict gives back None, we prefer an empty dict.**
> **- If an element has only inner text, xmltodict gives back a str, we prefer a dict with #text.**
> **So the contents will start with a dict and contains only dicts and lists down the road with no lists in lists!**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, path: str)  
  
  
  
  
## Properties  
  
- <small>(get)</small> **path** `->` str   
  
## Methods  
  
**load**(self, create_if_not_found: bool=False) `->` dict  
  
  
  
**save**(self, content: dict)  
  
  
  
  
