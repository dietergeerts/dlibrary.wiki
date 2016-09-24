# __NAME__

dlibrary.dialog_custom - Used for all custom dialog stuff. Most of it is internal business.

# __CLASSES__

builtins.object
    AbstractDataContext
        AbstractControl
            AbstractFieldControl
                EditText
                PullDownMenu
            AbstractGroupControl
                GroupBox
                TabPane
            AbstractListControl
                ListBox
                ListBrowser
            Button
            Separator
            StaticText
            TabControl
        Dialog
    AlignEdgeEnum
    AlignFactory
    AlignMode
    Column
    ControlFactory
    ControlTypeEnum
    DisplayTypeEnum
    Layout
    TextAlignEnum
    TextStyleEnum
dlibrary.utility.AbstractPropertyClassDecorator(builtins.object)
    Align
dlibrary.utility.AbstractXmlFile(builtins.object)
    AbstractActivePlugInDialogXmlFile

## class __AbstractActivePlugInDialogXmlFile__
****************************************

### __descriptors__
****************************************
#### __path__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_name: str, active_plugin_type: str):

:type active_plugin_type: ActivePlugInType(Enum)

#### def __load__ = load_with_lists(*args, **kwargs):


#### def __save__(self, content: dict):


## class __AbstractControl__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str=''):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __AbstractDataContext__
****************************************

### __descriptors__
****************************************
#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, data_context: object):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Will be used only by the topmost one, the Dialog, as all the rest are AbstractControl objects.
# That's why we use the default to have no error thrown, and an attr should be found if it was declared.

## class __AbstractFieldControl__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_value: str, data_items: str):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __AbstractGroupControl__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str):


#### def __add_controls__(self, controls: tuple, layout: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __AbstractListControl__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, data_values: tuple):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __Align__
****************************************
Decorator to set how a control will be aligned.


### __methods__
****************************************
#### def __\__call__\__(self, cls):


#### def __\__init__\__(self, mode):

:type mode: AlignMode(Enum) || {Layout(Enum): AlignMode(Enum)}

#### def __get_alignment__(cls, control: object, layout: int) -> int:

:type layout: Layout(Enum)
:rtype: AlignMode(Enum)

#### def __has_alignment__(cls, control: object, layout: int) -> bool:

:type layout: Layout(Enum)

#### def __has_decorator__(cls, obj: object):


#### AlignEdgeEnum
__AlignEdgeEnum__ = <class 'dlibrary.dialog_custom.AlignEdgeEnum'>

## class __AlignFactory__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self):


#### def __generate_align_id__(self) -> int:


#### AlignMode
__AlignMode__ = <class 'dlibrary.dialog_custom.AlignMode'>

## class __Button__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_command: str, caption: str):

:param data_command: Must resolve to an ObservableCommand up the data context tree.
:raises ValueError: if data_command is not a string, or an empty string.
:raises ValueError: if caption is not a string, or an empty string.

#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __Column__
****************************************

### __descriptors__
****************************************
#### __control_type__

#### __data_value__

#### __display_type__

#### __header__

#### __text_align__

#### __width__

### __methods__
****************************************
#### def __\__init__\__(self, header: str, width: int, control_type: int, display_type: int, text_align: int, data_value: str):


## class __ControlFactory__
****************************************

### __methods__
****************************************
#### def __\__init__\__(self):


#### def __create_control__(self, dialog_id: int, name: str, data: dict, data_parent: AbstractDataContext) -> AbstractControl:


#### def __create_controls__(self, dialog_id: int, controls: list, data_parent: AbstractDataContext) -> tuple:


#### ControlTypeEnum
__ControlTypeEnum__ = <class 'dlibrary.dialog_custom.ControlTypeEnum'>

## class __Dialog__
****************************************

### __descriptors__
****************************************
#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_file: AbstractActivePlugInDialogXmlFile, data_context: object):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Will be used only by the topmost one, the Dialog, as all the rest are AbstractControl objects.
# That's why we use the default to have no error thrown, and an attr should be found if it was declared.

#### def __show__(self) -> bool:


#### DisplayTypeEnum
__DisplayTypeEnum__ = <class 'dlibrary.dialog_custom.DisplayTypeEnum'>

## class __EditText__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_value: str, data_items: str, width: int, height: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __GroupBox__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, header: str, border: bool):


#### def __add_controls__(self, controls: tuple, layout: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


#### Layout
__Layout__ = <class 'dlibrary.dialog_custom.Layout'>

## class __ListBox__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, data_value: str, width: int, height: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __ListBrowser__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_items: str, data_selected_items: str, index: bool, columns: tuple, width: int, height: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __PullDownMenu__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled: str, data_available_items: str, data_value: str, data_items: str, width: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __Separator__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __StaticText__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, text: str, width: int, style: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __TabControl__
****************************************

### __descriptors__
****************************************
#### __at_align__

#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractDataContext, data_context: str, data_disabled):


#### def __add_tab_panes__(self, tab_panes: tuple):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


## class __TabPane__
****************************************

### __descriptors__
****************************************
#### __control_id__

#### __data_context_changed__

### __methods__
****************************************
#### def __\__init__\__(self, dialog_id: int, control_id: int, help_text: str, data_parent: AbstractControl, data_context: str, data_disabled: str, header: str):


#### def __add_controls__(self, controls: tuple, layout: int):


#### def __getattr__(self, name: str, default: object=None) -> object:

# Overridden from AbstractDataContext, as this is never the topmost one!

#### def __setup__(self, register_event_handler: <built-in function callable>):


#### TextAlignEnum
__TextAlignEnum__ = <class 'dlibrary.dialog_custom.TextAlignEnum'>

#### TextStyleEnum
__TextStyleEnum__ = <class 'dlibrary.dialog_custom.TextStyleEnum'>

# __FILE__

d:\development\vw libraries\dlibrary\dlibrary\dialog_custom.py

