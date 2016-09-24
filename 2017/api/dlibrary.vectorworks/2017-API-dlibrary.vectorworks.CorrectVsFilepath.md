# <small>dlibrary.vectorworks.</small>CorrectVsFilepath  
  
> **Decorator to correct file paths from old vs calls that use HFS paths on MacOS.**
> 
> **Patrick Stanford <patstanford@coviana.com> on the VectorScript Discussion List:**
> 
> **Since Mac OS 10, as they're rewritten it using UNIX kernel, the mac uses Posix natively. Since VW predates that,**
> **the old calls use HFS paths and need to be converted for newer APIs. You can ask VW to do the conversion, as simply**
> **replacing the characters are not enough (Posix uses volume mounting instead of drive names). This can be done**
> **through vs.ConvertHSF2PosixPath().**  
  
## Base classes  
  
- **object** <small>The most base type</small>  
  
