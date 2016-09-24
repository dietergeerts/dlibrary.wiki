# **MODULE dlibrary.dialog_predefined**  
  
Used for predefined dialogs. Also for use by other modules.  
  
# CLASSES  
  
builtins.object  
........[Alert](#markdown-header-alert)(builtins.object)  
................[PlugInFileFileNotFoundErrorAlert](#markdown-header-pluginfilefilenotfounderroralert)(Alert)  
................[PlugInFileOsErrorAlert](#markdown-header-pluginfileoserroralert)(Alert)  
................[PlugInFilePermissionErrorAlert](#markdown-header-pluginfilepermissionerroralert)(Alert)  
................[PlugInFileVsExceptionAlert](#markdown-header-pluginfilevsexceptionalert)(Alert)  
........[AlertType](#markdown-header-alerttype)(builtins.object)  
  
--------------------------------------------------------------------------------
  
## class **Alert**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, alert_type: int, text: str, advice: str='')  
  
  
  
  
  
### **show**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AlertType**(builtins.object)  
  
  
  
- **CRITICAL** = 0  
- **INFO** = 2  
- **SUCCESS** = 3  
- **WARNING** = 1  
--------------------------------------------------------------------------------
  
## class **PlugInFileFileNotFoundErrorAlert**(Alert)  
  
  
  
### \> Alert > builtins.object  
  
### **\_\_init\_\_**(self, filename: str)  
  
  
  
  
  
### **show**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **PlugInFileOsErrorAlert**(Alert)  
  
  
  
### \> Alert > builtins.object  
  
### **\_\_init\_\_**(self, filename: str)  
  
  
  
  
  
### **show**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **PlugInFilePermissionErrorAlert**(Alert)  
  
  
  
### \> Alert > builtins.object  
  
### **\_\_init\_\_**(self, filename: str)  
  
  
  
  
  
### **show**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **PlugInFileVsExceptionAlert**(Alert)  
  
  
  
### \> Alert > builtins.object  
  
### **\_\_init\_\_**(self, plugin_name: str)  
  
  
  
  
  
### **show**(self)  
  
  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\dialog_predefined.py  
  
