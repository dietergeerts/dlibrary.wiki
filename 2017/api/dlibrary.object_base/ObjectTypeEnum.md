# <small>dlibrary.object_base.</small>ObjectTypeEnum  
  
> **Holds all object type constants in human readable/understandable names.**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constants  
  
- **CLASS_DEFINITION** <small>(94)</small>  
- **GRADIENT_FILL_DEFINITION** <small>(120)</small>  
- **GROUP** <small>(11)</small>  
- **HATCH_FILL_DEFINITION** <small>(66)</small>  
- **IMAGE_FILL_DEFINITION** <small>(119)</small>  
- **LINE_STYLE_DEFINITION** <small>(96)</small>  
- **LOCUS** <small>(17)</small>  
- **NONE** <small>(0)</small>  
- **PLUGIN_OBJECT** <small>(86)</small>  
- **RECORD_DEFINITION** <small>(47)</small>  
- **RECTANGLE** <small>(3)</small>  
- **SYMBOL** <small>(15)</small>  
- **SYMBOL_DEFINITION** <small>(16)</small>  
- **TILE_FILL_DEFINITION** <small>(108)</small>  
  
## Static methods  
  
**get**(handle_or_name: 'vs.Handle | str') `->` int  
  
> Gets the object type based on the handle or name.
> In VW, both are keys, but name isn't always provided. Also, some vs calls work with handles, others with names.
>   
> :returns: None if the handle or name doesn't references an actual object.  
  
  
