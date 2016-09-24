# <small>dlibrary.document.</small>Units  
  
  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
## Static methods  
  
**resolve\_length\_units**(dimension: 'float | str | tuple') `->` 'float | tuple'  
  
> Will return the same, but length unit strings will be transformed to floats.
> For a float or str dimension, this will return a float.
> For a tuple, which would be a point, this will return a tuple of floats.  
  
**to\_area\_string**(araa_in_area_units: float, with_unit_mark: bool=False) `->` str  
  
  
  
**to\_area\_units**(area_in_square_inches: float) `->` float  
  
  
  
**to\_cubic\_inches**(volume_in_volume_units: float) `->` float  
  
  
  
**to\_inches**(length_in_length_units_or_str: 'float || str') `->` float  
  
  
  
**to\_length\_string**(length_in_length_units: float, with_unit_mark: bool=False) `->` str  
  
  
  
**to\_length\_units**(length_in_inches_or_str: 'float || str') `->` float  
  
  
  
**to\_square\_inches**(area_in_area_units: float) `->` float  
  
  
  
**to\_volume\_string**(volume_in_volume_units: float, with_unit_mark: bool=False) `->` str  
  
  
  
**to\_volume\_units**(volume_in_cubic_inches: float) `->` float  
  
  
  
  
## Properties  
  
- <small>(get)</small> **length\_precision** `->` int   
  
