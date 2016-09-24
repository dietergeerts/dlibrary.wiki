# <small>dlibrary.vectorworks.</small>ActivePlugin  
  
> **Singleton to represent the currently executing plugin, hence 'active'.**
> 
> **Note that this is a singleton in the view of the currently executing plugin script.**
> **Be aware of this when changing this class' functionality.**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Properties  
  
- <small>(get)</small> **handle** `->` vs.Handle <small>-- Will return the instance or definition handle of an object plugin.</small>  
- <small>(get)</small> **instance** `->` 'PluginObject' <small>-- Will return the instance, represented by PluginObject, or None if in definition 'mode'.</small>  
- <small>(get)</small> **name** `->` str <small>-- Will return the name of the menu/tool/object plugin.</small>  
  
