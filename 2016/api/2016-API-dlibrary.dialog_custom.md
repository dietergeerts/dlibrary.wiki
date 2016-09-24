# **MODULE dlibrary.dialog_custom**  
  
Used for all custom dialog stuff. Most of it is internal business.  
  
# CLASSES  
  
builtins.object  
........[AbstractDataContext](#markdown-header-abstractdatacontext)(builtins.object)  
................[AbstractControl](#markdown-header-abstractcontrol)(AbstractDataContext)  
........................[AbstractFieldControl](#markdown-header-abstractfieldcontrol)(AbstractControl)  
................................[AbstractChoiceControl](#markdown-header-abstractchoicecontrol)(AbstractFieldControl)  
........................................[PullDownMenu](#markdown-header-pulldownmenu)(AbstractChoiceControl)  
........................................[ResourcePullDownMenu](#markdown-header-resourcepulldownmenu)(AbstractChoiceControl)  
................................[CheckBox](#markdown-header-checkbox)(AbstractFieldControl)  
................................[EditText](#markdown-header-edittext)(AbstractFieldControl)  
........................[AbstractGroupControl](#markdown-header-abstractgroupcontrol)(AbstractControl)  
................................[GroupBox](#markdown-header-groupbox)(AbstractGroupControl)  
................................[TabPane](#markdown-header-tabpane)(AbstractGroupControl)  
........................[AbstractListControl](#markdown-header-abstractlistcontrol)(AbstractControl)  
................................[ListBox](#markdown-header-listbox)(AbstractListControl)  
................................[ListBrowser](#markdown-header-listbrowser)(AbstractListControl)  
........................[Button](#markdown-header-button)(AbstractControl)  
........................[Separator](#markdown-header-separator)(AbstractControl)  
........................[StaticText](#markdown-header-statictext)(AbstractControl)  
........................[TabControl](#markdown-header-tabcontrol)(AbstractControl)  
................[Dialog](#markdown-header-dialog)(AbstractDataContext)  
........[AlignEdgeEnum](#markdown-header-alignedgeenum)(builtins.object)  
........[AlignFactory](#markdown-header-alignfactory)(builtins.object)  
........[AlignMode](#markdown-header-alignmode)(builtins.object)  
........[Column](#markdown-header-column)(builtins.object)  
........[ControlFactory](#markdown-header-controlfactory)(builtins.object)  
........[ControlTypeEnum](#markdown-header-controltypeenum)(builtins.object)  
........[DisplayTypeEnum](#markdown-header-displaytypeenum)(builtins.object)  
........[Layout](#markdown-header-layout)(builtins.object)  
........[TextAlignEnum](#markdown-header-textalignenum)(builtins.object)  
........[TextStyleEnum](#markdown-header-textstyleenum)(builtins.object)  
dlibrary.utility.AbstractPropertyClassDecorator(builtins.object)  
........[Align](#markdown-header-align)(dlibrary.utility.AbstractPropertyClassDecorator)  
dlibrary.utility.AbstractXmlFile(builtins.object)  
........[AbstractActivePlugInDialogXmlFile](#markdown-header-abstractactiveplugindialogxmlfile)(dlibrary.utility.AbstractXmlFile)  
  
--------------------------------------------------------------------------------
  
## class **AbstractActivePlugInDialogXmlFile**(dlibrary.utility.AbstractXmlFile)  
  
  
  
### \> dlibrary.utility.AbstractXmlFile > builtins.object  
  
### **\_\_init\_\_**(self, dialog_name: str, active_plugin_type: str)  
  
> :type active\_plugin\_type: ActivePlugInType(Enum)  
  
  
  
### **load** = load_with_lists(*args, **kwargs)  
  
  
  
  
### **path** `GET` ``  
  
  
  
### **save**(self, content: dict)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractChoiceControl**(AbstractFieldControl)  
  
  
  
### \> AbstractFieldControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_available_items: str, data_value: str, data_items: str)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractControl**(AbstractDataContext)  
  
  
  
### \> AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str='')  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractDataContext**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, data_context: object)  
  
  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Will be used only by the topmost one, the Dialog, as all the rest are AbstractControl objects.  
> # That's why we use the default to have no error thrown, and an attr should be found if it was declared.  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractFieldControl**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_value: str, data_items: str)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractGroupControl**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str)  
  
  
  
  
  
### **add\_controls**(self, controls: tuple, layout: int)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AbstractListControl**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, data_values: tuple)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Align**(dlibrary.utility.AbstractPropertyClassDecorator)  
  
Decorator to set how a control will be aligned.  
  
### \> dlibrary.utility.AbstractPropertyClassDecorator > builtins.object  
  
### **\_\_init\_\_**(self, mode)  
  
> :type mode: AlignMode(Enum) || {Layout(Enum): AlignMode(Enum)}  
  
  
  
### **get\_alignment**(cls, control: object, layout: int) -> int from abc.ABCMeta  
  
> :type layout: Layout(Enum)  
> :rtype: AlignMode(Enum)  
  
  
  
### **has\_alignment**(cls, control: object, layout: int) -> bool from abc.ABCMeta  
  
> :type layout: Layout(Enum)  
  
  
  
### **has\_decorator**(cls, obj: object) from abc.ABCMeta  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AlignEdgeEnum**(builtins.object)  
  
  
  
- **BOTTOM** = 2  
- **LEFT** = 3  
- **RIGHT** = 1  
--------------------------------------------------------------------------------
  
## class **AlignFactory**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self)  
  
  
  
  
  
### **generate\_align\_id**(self) -> int  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **AlignMode**(builtins.object)  
  
  
  
- **RESIZE** = 0  
- **SHIFT** = 1  
--------------------------------------------------------------------------------
  
## class **Button**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_command: str, caption: str)  
  
> :param data\_command: Must resolve to an ObservableCommand up the data context tree.  
> :raises ValueError: if data\_command is not a string, or an empty string.  
> :raises ValueError: if caption is not a string, or an empty string.  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **CheckBox**(AbstractFieldControl)  
  
  
  
### \> AbstractFieldControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_value: str, data_items: str, label: str)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Column**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self, header: str, width: int, control_type: int, display_type: int, text_align: int, data_value: str)  
  
  
  
  
### **control\_type** `GET` ``  
  
  
### **data\_value** `GET` ``  
  
  
### **display\_type** `GET` ``  
  
  
### **header** `GET` ``  
  
  
### **text\_align** `GET` ``  
  
  
### **width** `GET` ``  
  
  
--------------------------------------------------------------------------------
  
## class **ControlFactory**(builtins.object)  
  
  
  
  
### **\_\_init\_\_**(self)  
  
  
  
  
  
### **create\_control**(self, dialog_id: int, name: str, data: dict, data_parent: AbstractDataContext) -> AbstractControl  
  
  
  
  
  
### **create\_controls**(self, dialog_id: int, controls: list, data_parent: AbstractDataContext) -> tuple  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ControlTypeEnum**(builtins.object)  
  
  
  
- **MULTI\_ICON** = 7  
- **NUMBER** = 6  
- **RADIO\_ICON** = 2  
- **STATIC** = 1  
- **STATIC\_ICON** = 5  
- **TOGGLE** = 3  
- **TOGGLE\_ICON** = 4  
  
### **from\_string**(value: str) -> int  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Dialog**(AbstractDataContext)  
  
  
  
### \> AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_file: AbstractActivePlugInDialogXmlFile, data_context: object)  
  
  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Will be used only by the topmost one, the Dialog, as all the rest are AbstractControl objects.  
> # That's why we use the default to have no error thrown, and an attr should be found if it was declared.  
  
  
  
### **show**(self) -> bool  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **DisplayTypeEnum**(builtins.object)  
  
  
  
- **ICON\_ONLY** = 1  
- **TEXT\_AND\_ICON** = 3  
- **TEXT\_ONLY** = 0  
  
### **from\_string**(value: str) -> int  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **EditText**(AbstractFieldControl)  
  
  
  
### \> AbstractFieldControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_value: str, data_items: str, width: int, height: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **GroupBox**(AbstractGroupControl)  
  
  
  
### \> AbstractGroupControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, header: str, border: bool)  
  
  
  
  
  
### **add\_controls**(self, controls: tuple, layout: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Layout**(builtins.object)  
  
  
  
- **HORIZONTAL** = 2  
- **VERTICAL** = 1  
  
### **from\_string**(value: str) -> int  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ListBox**(AbstractListControl)  
  
  
  
### \> AbstractListControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, data_value: str, width: int, height: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ListBrowser**(AbstractListControl)  
  
  
  
### \> AbstractListControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, index: bool, columns: tuple, width: int, height: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **PullDownMenu**(AbstractChoiceControl)  
  
  
  
### \> AbstractChoiceControl > AbstractFieldControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_available_items: str, data_value: str, data_items: str, width: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **ResourcePullDownMenu**(AbstractChoiceControl)  
  
  
  
### \> AbstractChoiceControl > AbstractFieldControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_available_items: str, data_value: str, data_items: str)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **Separator**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **StaticText**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, text: str, width: int, style: int)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **TabControl**(AbstractControl)  
  
  
  
### \> AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled)  
  
  
  
  
  
### **add\_tab\_panes**(self, tab_panes: tuple)  
  
  
  
  
### **at\_align** `GET` ``  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **TabPane**(AbstractGroupControl)  
  
  
  
### \> AbstractGroupControl > AbstractControl > AbstractDataContext > builtins.object  
  
### **\_\_init\_\_**(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractControl, data_context: str, data_disabled: str, header: str)  
  
  
  
  
  
### **add\_controls**(self, controls: tuple, layout: int)  
  
  
  
  
### **control\_id** `GET` ``  
  
  
### **data\_context\_changed** `GET` ``  
  
  
  
### **getattr**(self, name: str, default: object=None) -> object  
  
> # Overridden from AbstractDataContext, as this is never the topmost one!  
  
  
  
### **setup**(self, register_event_handler: <built-in function callable>)  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **TextAlignEnum**(builtins.object)  
  
  
  
- **CENTER** = 2  
- **LEFT** = 1  
- **RIGHT** = 3  
  
### **from\_string**(value: str) -> int  
  
  
  
  
--------------------------------------------------------------------------------
  
## class **TextStyleEnum**(builtins.object)  
  
  
  
- **BOLD** = 2  
- **CAPTION** = 1  
- **REDUCED** = 3  
- **REGULAR** = 0  
  
### **from\_string**(value: str) -> int  
  
  
  
  
  
# FILE  
  
d:\development\vw libraries\dlibrary\dlibrary\dialog_custom.py  
  
