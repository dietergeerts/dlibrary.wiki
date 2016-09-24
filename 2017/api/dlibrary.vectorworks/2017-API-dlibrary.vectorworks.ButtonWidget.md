# <small>dlibrary.vectorworks.</small>ButtonWidget  
  
> **Represents a button on the object info-pallet.**  
  
## Base classes  
  
- **[AbstractWidget](..\2017-API-dlibrary.vectorworks.AbstractWidget)** <small>Abstract base class for object info-pallet widgets.</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, label: str, on_click: '() `->` None', is_visible: '() `->` bool'=None, is_enabled: '() `->` bool'=None)  
  
  
  
  
## Properties  
  
- <small>(get)</small> **has\_custom\_enabling** `->` bool <small>-- Returns whether the widget has an enabled check set.</small>  
- <small>(get)</small> **has\_custom\_visibility** `->` bool <small>-- Returns whether the widget has a visibility check set.</small>  
- <small>(get)</small> **id** `->` int <small>-- Returns the id that was given while adding it to the OIP.</small>  
  
## Methods  
  
**add**(self, widget_id: int)  
  
> Adds the widget to the object info-pallet with the given id.  
  
**click**(self)  
  
> Execute the user's widget click.  
  
**update**(self)  
  
> Update the widget visibility and enabled status.  
  
  
