# <small>dlibrary.utility.</small>SingletonABCMeta  
  
> **For singletons that are derived from abstract classes.**  
  
## Base classes  
  
- **[SingletonMeta](..\2017-API-dlibrary.utility.SingletonMeta)** <small></small>  
- **ABCMeta** <small>Metaclass for defining Abstract Base Classes (ABCs).</small>  
  
## Static methods  
  
**\_\_new\_\_**(mcls, name, bases, namespace)  
  
  
  
  
## Methods  
  
**\_\_instancecheck\_\_**(cls, instance)  
  
> Override for isinstance(instance, cls).  
  
**\_\_subclasscheck\_\_**(cls, subclass)  
  
> Override for issubclass(subclass, cls).  
  
**register**(cls, subclass)  
  
> Register a virtual subclass of an ABC.
> 
> Returns the subclass, to allow usage as a class decorator.  
  
  
