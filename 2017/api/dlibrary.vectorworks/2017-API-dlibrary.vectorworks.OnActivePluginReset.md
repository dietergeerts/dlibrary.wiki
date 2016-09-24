# <small>dlibrary.vectorworks.</small>OnActivePluginReset  
  
> **Decorator for setting a reset callback with reset args for an event-enabled plugin.**
> 
> **(!) If you don't need the reset args, then use OnActivePluginEvent, as it creates more overhead for VW.**
> **The function which we decorate will execute first, to enable extra initialization prior to the callback.**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, callback: '(AbstractResetArgs) `->` None')  
  
  
  
  
