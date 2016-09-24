# <small>dlibrary.document.</small>Document  
  
> **Class to represent the active document.**
> **Python scripts are always executed in context of the currently active document, that's why this is a singleton.**  
  
## Base classes  
  
- **[IDocumentAttributes](..\2017-API-dlibrary.document.IDocumentAttributes)** <small>Interface for handling document attributes.</small>  
  
## Properties  
  
- <small>(get)</small> **design\_layers**'   
- <small>(get)</small> **directory** `->` str   
- <small>(get)</small> **filename** `->` str   
- <small>(get)</small> **filepath** `->` str   
- <small>(get/set)</small> **fill** `->` 'PatternFillEnum | T <= AbstractVectorFill'   
- <small>(get)</small> **layers**'   
- <small>(get/set)</small> **line** <small>-- ":rtype: PatternFillEnum | T <= AbstractVectorLine</small>  
- <small>(get)</small> **saved** `->` bool   
- <small>(get)</small> **sheet\_layers**'   
- <small>(get/set)</small> **text\_size** `->` float <small>-- Text size in points</small>  
  
