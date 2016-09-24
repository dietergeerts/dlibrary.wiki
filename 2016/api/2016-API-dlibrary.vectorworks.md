# **MODULE dlibrary.vectorworks**  
  
Module for all Vectorworks related stuff, like settings and active plug-in features.  
  
# CLASSES  
  
builtins.object  
........[AbstractActivePlugInParameters](#markdown-header-abstractactivepluginparameters)(builtins.object)  
........[AbstractResetArgs](#markdown-header-abstractresetargs)(builtins.object)  
................[CreationResetArgs](#markdown-header-creationresetargs)(AbstractResetArgs)  
................[EmptyResetArgs](#markdown-header-emptyresetargs)(AbstractResetArgs)  
................[ParameterChangedResetArgs](#markdown-header-parameterchangedresetargs)(AbstractResetArgs)  
........[AbstractWidget](#markdown-header-abstractwidget)(builtins.object)  
................[ButtonWidget](#markdown-header-buttonwidget)(AbstractWidget)  
................[ParameterWidget](#markdown-header-parameterwidget)(AbstractWidget)  
................[SeparatorWidget](#markdown-header-separatorwidget)(AbstractWidget)  
................[StaticTextWidget](#markdown-header-statictextwidget)(AbstractWidget)  
........[ActivePlugIn](#markdown-header-activeplugin)(builtins.object)  
........[ActivePlugInDoubleClickBehaviour](#markdown-header-activeplugindoubleclickbehaviour)(builtins.object)  
........[ActivePlugInEvent](#markdown-header-activepluginevent)(builtins.object)  
........[ActivePlugInFontStyleEnabled](#markdown-header-activepluginfontstyleenabled)(builtins.object)  
........[ActivePlugInInfo](#markdown-header-activeplugininfo)(builtins.object)  
........[ActivePlugInInfoPallet](#markdown-header-activeplugininfopallet)(builtins.object)  
........[ActivePlugInOnEvent](#markdown-header-activepluginonevent)(builtins.object)  
........[ActivePlugInOnReset](#markdown-header-activepluginonreset)(builtins.object)  
........[ActivePlugInType](#markdown-header-activeplugintype)(builtins.object)  
........[DoubleClickBehaviour](#markdown-header-doubleclickbehaviour)(builtins.object)  
........[PlatformEnum](#markdown-header-platformenum)(builtins.object)  
........[Security](#markdown-header-security)(builtins.object)  
........[Vectorworks](#markdown-header-vectorworks)(builtins.object)  
dlibrary.utility.AbstractXmlFile(builtins.object)  
........[AbstractActivePlugInDrawingXmlFile](#markdown-header-abstractactiveplugindrawingxmlfile)(dlibrary.utility.AbstractXmlFile)  
........[AbstractActivePlugInXmlFile](#markdown-header-abstractactivepluginxmlfile)(dlibrary.utility.AbstractXmlFile)  
................[AbstractActivePlugInPrefsXmlFile](#markdown-header-abstractactivepluginprefsxmlfile)(AbstractActivePlugInXmlFile)  
  
--------------------------------------------------------------------------------
  
## class **AbstractActivePlugInDrawingXmlFile**(dlibrary.utility.AbstractXmlFile)  
  
  
  
### \> dlibrary.utility.AbstractXmlFile > builtins.object  
  
### **\_\_init\_\_**(self)  
  
  
  
  
  
### **load**(self, create_if_not_found: bool=False) -> dict  
  
  
  
  
### **path** `GET` ``  
  
  
  
### **save**(self, content: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractActivePlugInParameters**(builtins.object)  
  
  
Vectorworks will always give you the initial values of parameters. So when changing them inside your script,
you'll still get the initial values. Therefore we'll create some sort of cache to remember the current values.  
  
  
### **\_\_init\_\_**(self)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractActivePlugInPrefsXmlFile**(AbstractActivePlugInXmlFile)  
  
  
  
### \> AbstractActivePlugInXmlFile > dlibrary.utility.AbstractXmlFile > builtins.object  
  
### **\_\_init\_\_**(self, active_plugin_type: str)  
  
> :type active\_plugin\_type: ActivePlugInType(Enum)  
  
  
  
### **load**(self, create_if_not_found: bool=False) -> dict  
  
  
  
  
### **path** `GET` ``  
  
  
  
### **save**(self, content: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractActivePlugInXmlFile**(dlibrary.utility.AbstractXmlFile)  
  
  
  
### \> dlibrary.utility.AbstractXmlFile > builtins.object  
  
### **\_\_init\_\_**(self, active_plugin_type: str, suffix: str)  
  
> :type active\_plugin\_type: ActivePlugInType(Enum)  
  
  
  
### **load**(self, create_if_not_found: bool=False) -> dict  
  
  
  
  
### **path** `GET` ``  
  
  
  
### **save**(self, content: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractResetArgs**(builtins.object)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractWidget**(builtins.object)  
  
Abstract base class for object info pallet widgets.  
  
  
### **\_\_init\_\_**(self, visible: <built-in function callable>=None)  
  
> :type visible: () -> bool  
  
  
  
### **add\_to\_info\_pallet**(self, widget_id: int)  
  
> Adds the widget to the object info pallet, giving it an id.  
  
  
### **custom\_visibility** `GET` `:rtype: bool`  
  
  
  
### **update**(self, widget_id: int)  
  
> Will be called internally to update the visibility status of the widget, if it has custom visibility.  
> The widget\_id is given, as I couldn't find a solution to save it here, for some reason it didn't work. -Dieter.  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugIn**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self)  
  
  
  
  
### **handle** `GET` ``  
  
  
### **name** `GET` ``  
  
  
### **origin** `GET` `:rtype: (float, float)`  
  
  
### **parameters** `GET` ``  
  
  
### **rotation** `GET` `:rtype: float`  
  
  
### **version** `GET/SET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInDoubleClickBehaviour**(builtins.object)  
  
Decorator to set the double click behaviour for an event-enabled plug-in.  
  
  
### **\_\_init\_\_**(self, behaviour: int=0, callback: <built-in function callable>=None)  
  
> :type behaviour: DoubleClickBehaviour  
> :type callback: (self) -> None || () -> None  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInEvent**(builtins.object)  
  
  
  
- **VSO\_ON\_ADD\_STATE** = 44  
- **VSO\_ON\_DOUBLE\_CLICK** = 7  
- **VSO\_ON\_INITIALIZATION** = 5  
- **VSO\_ON\_RESET** = 3  
- **VSO\_ON\_WIDGET\_CLICK** = 35  
- **VSO\_ON\_WIDGET\_PREP** = 41  
--------------------------------------------------------------------------------
  
## class **ActivePlugInFontStyleEnabled**(builtins.object)  
  
Decorator for setting the plug-in font style enabled.  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInInfo**(builtins.object)  
  
Decorator to initialize the active plugin. This should be used on the main run method of the plugin!  
  
  
### **\_\_init\_\_**(self, version: str)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInInfoPallet**(builtins.object)  
  
Decorator for setting the info pallet for an event-enabled plug-in.  
  
  
### **\_\_init\_\_**(self, widgets: list)  
  
> :type widgets: list[AbstractWidget]  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInOnEvent**(builtins.object)  
  
Decorator for setting an event callback for an event-enabled plug-in.  
  
  
### **\_\_init\_\_**(self, event: int, callback: <built-in function callable>)  
  
> :type callback: (self, int) -> None || (int) -> None  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInOnReset**(builtins.object)  
  
Decorator for setting a reset callback for an event-enabled plug-in.  
  
  
### **\_\_init\_\_**(self, callback: <built-in function callable>, with_args: bool=False)  
  
> :type callback: (self, AbstractResetArgs) -> None || (AbstractResetArgs) -> None  
  
  
--------------------------------------------------------------------------------
  
## class **ActivePlugInType**(builtins.object)  
  
  
  
- **MENU** = .vsm  
- **OBJECT** = .vso  
- **TOOL** = .vst  
--------------------------------------------------------------------------------
  
## class **ButtonWidget**(AbstractWidget)  
  
  
  
### \> AbstractWidget > builtins.object  
  
### **\_\_init\_\_**(self, text: str, on_click: <built-in function callable>, reset: bool=False, visible: <built-in function callable>=None)  
  
> :param reset: If true, the pio instance will be reset after the on\_click def.  
> :type visible: () -> bool  
  
  
  
### **add\_to\_info\_pallet**(self, widget_id: int)  
  
  
  
  
### **custom\_visibility** `GET` `:rtype: bool`  
  
  
### **on\_click** `GET` ``  
  
  
  
### **update**(self, widget_id: int)  
  
> Will be called internally to update the visibility status of the widget, if it has custom visibility.  
> The widget\_id is given, as I couldn't find a solution to save it here, for some reason it didn't work. -Dieter.  
  
  
--------------------------------------------------------------------------------
  
## class **CreationResetArgs**(AbstractResetArgs)  
  
  
  
### \> AbstractResetArgs > builtins.object  
  
--------------------------------------------------------------------------------
  
## class **DoubleClickBehaviour**(builtins.object)  
  
  
  
- **CUSTOM\_EVENT** = 1  
- **DEFAULT** = 0  
- **PROPERTIES\_DIALOG** = 2  
- **RESHAPE\_MODE** = 3  
--------------------------------------------------------------------------------
  
## class **EmptyResetArgs**(AbstractResetArgs)  
  
  
  
### \> AbstractResetArgs > builtins.object  
  
--------------------------------------------------------------------------------
  
## class **ParameterChangedResetArgs**(AbstractResetArgs)  
  
  
  
### \> AbstractResetArgs > builtins.object  
  
### **\_\_init\_\_**(self, index: int)  
  
  
  
  
### **name** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **ParameterWidget**(AbstractWidget)  
  
  
  
### \> AbstractWidget > builtins.object  
  
### **\_\_init\_\_**(self, parameter: str, visible: <built-in function callable>=None)  
  
> :type visible: () -> bool  
  
  
  
### **add\_to\_info\_pallet**(self, widget_id: int)  
  
  
  
  
### **custom\_visibility** `GET` `:rtype: bool`  
  
  
  
### **update**(self, widget_id: int)  
  
> Will be called internally to update the visibility status of the widget, if it has custom visibility.  
> The widget\_id is given, as I couldn't find a solution to save it here, for some reason it didn't work. -Dieter.  
  
  
--------------------------------------------------------------------------------
  
## class **PlatformEnum**(builtins.object)  
  
Enum to identify the platform Vectorworks is running on.  
  
- **MAC\_OS** = 1  
- **WINDOWS** = 2  
--------------------------------------------------------------------------------
  
## class **Security**(builtins.object)  
  
  
Decorator to secure a function based on the dongle and VW version running.
Make sure you use this as the topmost decorator in order for the check to be the first thing that will happen!
If your plugin is event enabled, then make sure that you have the following order:
    @ActivePlugInInfo
    @ActivePlugInSetup > before security, as we'll setup the info pallet here!
    @Security
    @ActivePlugInEvents
This is because everything under @Security will not run if the user has no permission!  
  
  
### **\_\_init\_\_**(self, version: str, dongles: set=None)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **SeparatorWidget**(AbstractWidget)  
  
  
  
### \> AbstractWidget > builtins.object  
  
### **\_\_init\_\_**(self, text: str='', visible: <built-in function callable>=None)  
  
> :type visible: () -> bool  
  
  
  
### **add\_to\_info\_pallet**(self, widget_id: int)  
  
  
  
  
### **custom\_visibility** `GET` `:rtype: bool`  
  
  
  
### **update**(self, widget_id: int)  
  
> Will be called internally to update the visibility status of the widget, if it has custom visibility.  
> The widget\_id is given, as I couldn't find a solution to save it here, for some reason it didn't work. -Dieter.  
  
  
--------------------------------------------------------------------------------
  
## class **StaticTextWidget**(AbstractWidget)  
  
  
  
### \> AbstractWidget > builtins.object  
  
### **\_\_init\_\_**(self, text: str='', visible: <built-in function callable>=None)  
  
> :type visible: () -> bool  
  
  
  
### **add\_to\_info\_pallet**(self, widget_id: int)  
  
  
  
  
### **custom\_visibility** `GET` `:rtype: bool`  
  
  
  
### **update**(self, widget_id: int)  
  
> Will be called internally to update the visibility status of the widget, if it has custom visibility.  
> The widget\_id is given, as I couldn't find a solution to save it here, for some reason it didn't work. -Dieter.  
  
  
--------------------------------------------------------------------------------
  
## class **Vectorworks**(builtins.object)  
  
Singleton class to represent the running Vectorworks instance.  
  
  
### **clear\_message**()  
  
  
  
  
### **dongle** `GET` ``  
  
  
  
### **get\_file\_path\_of\_active\_document**(self) -> str  
  
  
  
  
  
### **get\_folder\_path\_of\_active\_document**(self) -> str  
  
  
  
  
  
### **get\_folder\_path\_of\_plugin\_file**(self, filename: str) -> str  
  
  
  
  
### **platform** `GET` ``  
  
  
  
### **show\_message**(message: str)  
  
  
  
  
### **version** `GET` `Vectorworks' main version, like '12.5', or '2016'.

:rtype: str`  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\vectorworks.py  
  
