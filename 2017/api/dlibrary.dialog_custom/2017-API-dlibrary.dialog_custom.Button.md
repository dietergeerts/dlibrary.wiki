# <small>dlibrary.dialog_custom.</small>Button  
  
  
  
## Base classes  
  
- **[AbstractControl](..\2017-API-dlibrary.dialog_custom.AbstractControl)** <small></small>  
  
## Constructor  
  
**\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: dlibrary.dialog_custom.AbstractDataContext, data_context: str, data_command: str, caption: str)  
  
> :param data_command: Must resolve to an ObservableCommand up the data context tree.  
> :raises ValueError: if data_command is not a string, or an empty string.  
> :raises ValueError: if caption is not a string, or an empty string.  
  
  
## Properties  
  
- <small>(get)</small> **at\_align**   
- <small>(get)</small> **control\_id** `->` int   
- <small>(get)</small> **data\_context\_changed** `->` dlibrary.utility.Event   
  
## Methods  
  
**getattr**(self, name: str, default: object=None) `->` object  
  
  
  
**setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
