# <small>dlibrary.utility.</small>OnErrorDoAndRetry  
  
> **Decorator for lazy-initialization, as an exception can occur because of missing stuff.**
> 
> **Sometimes, we want some initialization to be ran only when it's needed. This initialization will set our things on**
> **the instance or class. This decorator can be set on functions/properties that depends on these things. When they**
> **aren't available yet, an error will occur, thus actually saying that initialization isn't done yet. When this**
> **happen, we will run the handler function, with the same arguments, and try the function again.**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Constructor  
  
**\_\_init\_\_**(self, error: Exception, handler: '(*args, **kwargs) `->` None')  
  
  
  
  
