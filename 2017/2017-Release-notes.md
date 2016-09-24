# Upgrade from dlibrary v2016 to v2017

Following is a list with breaking changes that you'll need to address when upgrading your plugins for the new version.
We'll give examples where appropriate, and also try to elaborate on the change and why it was needed/wanted.

## dlibrary.criteria

**The criterion `has_record` now accepts a record definition instead of a record name.**

> A record definition is the type of record you're looking for, so expecting that instead of a name ensures that the 
> name really does lead to a record definition. You can use the **`ObjectRepository`** to retrieve it.

```
#!python

my_record_definition = ObjectRepository().get('MyRecordName')
found_objects = Criteria().has_record(my_record_definition).get()
```

## dlibrary.dialogs_custom

**The `active_plugin_type` parameter is removed from the `AbstractActivePlugInDialogXmlFile` class.**

> The parameter was needed for internal business and didn't gave the user any benefit. It's now internally solved in 
> another way to find the file, so the plugin type isn't needed anymore. Just go on and delete that nasty thing.

---

**The dialog title will not append the plugin version anymore.**

> This was removed because A, the version can't be retrieved by code and thus you had to set it in the beginning of the
> script run, and B, because we want to give the developer the freedom to decide what (s)he want as title.
>      
> Though currently there is no way to append something to the title through code, so you'll just have to setup the 
> title completely in the dialog's xml file.
    
## dlibrary.document

**The `DefinitionTypeEnum` has been removed in favor of `ObjectTypeEnum`**

> No need for an extra enum with types, all can go in the same enum for object types.

---

**The `name` parameter is removed from the `AbstractResource`, `SymbolDefinition` and `RecordDefinition` class.**

> The first parameter is the handle or the name, so that second parameter wasn't needed anymore. It was there for info.
> You shouldn't need to create objects yourself with it's constructor, you can always ask the **`ObjectRepository`**
> to get it for you.

---

**The `_handle` parameter is removed from the `AbstractResource` class.**

> Because of the introduction of **`AbstractKeyedObject`**, and this was for internal use.

---

**`place_symbol` has been removed from `SymbolDefinition`**

> Because placing of symbols has nothing to do with the definition. Instead, we created a function in the **`Symbol`**
> class: `create`, which you can use instead. This to reflect all other objects, which will eventually all have a 
> `create` method.

```
#!python

my_symbol_definition = ObjectRepository().get('MySymbolDefinitionName')
new_symbol = Symbol.create(my_symbol_definition, (0, 0), 45)
```

## dlibrary.object

**`RecordField` and `Record` has been moved to the `document` module.**

> Symbol definitions can also have records, and the `document` module can't have a dependency on the `objects` module.
> So this is a better place for all stuff that's record related.

---

**`IObjectRecords` has also been moved to the `document` module, and renamed to `IRecords`.**

> This was in response to the move of **`RecordField`** and **`Record`**. The `_object_handle` property has also been
> renamed to `_handle`, but that's for internal business.

## dlibrary.vectorworks

> This module has undergo the biggest change in order to provide better setup of plugins, keeping performance in mind.
> It should now be easier to code (and understand) the plugin setup and Vectorworks related stuff.

**`PlugIn` in names have been renamed to `Plugin`.**

> Plugin is one thing, and it's easier to code and use in code. So from now on, it's always plugin.

---

**`Platform` has been renamed to `PlatformEnum`**

> As Python 3.3 doesn't have any real enums, we'll always use the `Enum` suffix to indicate it's used as an enum.

---

**`__get_os_independent_file_path` has been extracted from the `Vectorworks` class into it's own decorator.**

> Although you shouldn't use it directly, this correction is needed for paths comming from older vs functions. Making
> it a decorator make the code more readable, and other modules can now use it because it's a public decorator.

```
#!python

@CorrectVsFilepath()
def method_that_returns_path() -> str
    return vs.GetFPathName()
```

---

**`dongle` property of `Vectorworks` class has been renamed to `user_id`**

> Because not all Vectorworks licenses uses dongles. The dongle id is the same as the last 6 digits of the serial
> number, and is always the same for 1 user, so that part is actually the user id.

---

**`get_folder_path_of_plugin_file` function in `Vectorworks` class has been renamed to `get_plugin_file_filepath`.**

> It's not only renamed, but now give the full filepath of the asked file, if found in any plugin folder. Most of the
> time, it's that what you want, get the full absolute path of a file in the plugin folder, like a settings file that
> is in the same folder as your plugin.

---

**`get_folder_path_of_active_document` and `get_file_path_of_active_document` have been removed from the `Vectorworks` 
class**

> They don't belong here, and they're not methods. Instead 2 properties have been added to the **`Document`** class
> in the **`document`** module: **`filepath`** and **`filename`**.

---

**The `show_message` and `clear_message` functions have been extracted from the `Vectorworks` class into their own
decorators.**

> This will let you write better code, as showing a message and clearing is never a plugin functionality, but always
> a form of feedback, which is given before or after something has been run (function), and could be the result of it.
> Because of now using decorators, it's easier to track your feedback and it doesn't dirty your main code.

```
#!python

# First clear the script message palette.
# Then run the function completely.
# Then show the result in the script message palette.
@ClearScriptMessage()
@ShowScriptMessage()
def run() -> str:
    return 'Script run is done.'
```

---

**The `ActivePlugInType` enum class has been removed.**

> It's not needed anymore. This was for internal use and we have recoded the stuff that needed this.

---

**The `Security` decorator has been renamed to `VectorworksSecurity` and has changed functionality.**

> The name now describes better what it does. The **`version`** parameter has stayed, but the **`dongles`** has been 
> renamed to **`user_ids`**. Also the alerts have been removed in favor of two callbacks you can give to the 
> decorator. This let's the developer choose what they want to do if access is denied, because maybe there need to be
> some sort of cleanup done, or resetting parameters. These callbacks will return the current version or user_id. For 
> convenience, the alerts have been moved to the `dialogs_predefined` module, for those that want to use them.

```
#!python

def my_feedback_function(data: str):
    pass

@VectorworksSecurity(version='2017', on_version_denied=my_feedback_function)
def run():
    pass

@VectorworksSecurity(user_ids={'123456'}, on_user_id_denied=my_feedback_function)
def run():
    pass
```

---

**The `version` property has been removed from the `ActivePlugIn` class.**

> This had to be set in the script, and we actually don't use it anymore.

---

**The `font_style_enabled` property has been removed from the `ActivePlugIn` class.**

> This has its own decorator now, so the code is contained and can easily be setup.

```
#!python

@ActivePluginFontStyleEnabled()
def run():
    pass
```

---

**The `parameters` property has been removed from `ActivePlugIn`.**

> It was only used internally, and you can get the record through other means, it doesn't belong here.

---

**The `origin` and `rotation` properties has been removed from `ActivePlugIn`.**

> They aren't exclusively to the active plugin. They are object properties. So we've added an **`instance`** property
> to the **`ActivePlugin`** class to get the instance, which will have these properties.

```
#!python

my_instance = ActivePlugin().instance
my_instance.origin = (100, 100)
my_instance.rotation = 45
```

---

**`ActivePlugInEvent` has been split into multiple decorators.**

> this was just doing too much. Code have been split to make it easier and more readable to setup your plugin. The
> base decorator for events is now **`OnActivePluginEvent`**, which you can use for all kinds of events. You'll
> normally only will use it for the reset event, if you don't wan the args, as the rest can be done with more
> specialized decorators, which do use this base one internally. There will always be an int argument given, though
> you rarely need it.
>
> If you need reset args (only for event-enabled plugins), you can use the **`OnActivePluginReset`** decorator.

```
#!python

def my_reset_callback(data: int):
    pass

@OnActivePluginEvent(ActivePluginEventEnum.VSO_ON_RESET, my_reset_callback)
def run():
    pass
```

---

**`ParameterChangedResetArgs` has been renamed to `ParameterChangeResetArgs`**

> To reflect the 'tone' like the others. We also use creation and not created....

---

**The widgets have been reworked for added functionality.**

> They now can all have callbacks for visibility, enabling and on click handler. Also the way we set the id has been
> changed to better the code. They all now have the following besides their own params:
>
> - is_visible: callable
> - is_enabled: callable
> - on_click: callable

---

**`ActivePlugInSetup` has been split up into `ActivePluginInfoPallet` and `ActivePluginDoubleClickBehaviour`.**

> So each has it's own responsibility and they can be set seperate. Code will be more readable too. The 
> **`ActivePluginDoubleClickBehaviour`** decorator will also accept the callback on custom event, so it's together,
> rather than having to add another decorator to catch the event.

---

**`AbstractActivePlugInParameters` has been renamed `AbstractActivePluginParameters` and the `_get_parameter` and
`_set_parameter` functions have been made public, so you don't need to create properties in between if you don't want
to.**

> Performance is also improved, by only doing vs calls when needed and as less as possible.

---

**The XmlFile classes have been removed as they only restricted file naming.**

> They restricted file naming for the developer, and did nothing functional otherwise, so they have been removed. The
> base class **`AbstractXmlFile`** can be used instead.
