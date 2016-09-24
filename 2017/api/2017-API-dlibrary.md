# dlibrary  
  
> **The DLibrary package, which serves as OOP wrapper around vs calls, to make plugin development way easier.**  
  
- **Author:** Dieter Geerts <dieter@dworks.be>  
- **Version:** 2017.0.0  
- **License:** MIT  
  

---

## <small>dlibrary.</small>criteria  
  
> Module for criteria, which is used for getting stuff (objects or properties of objects), based on criteria.  
  
- **[Criteria](2017-API-dlibrary.criteria.Criteria)** <small>Class to build up criteria and get stuff out of it.</small>  
  

---

## <small>dlibrary.</small>dialog_custom  
  
> Module for all custom dialog stuff. Mainly internal business.
> 
> Dialogs can be build by defining them inside an .xml file, and then creating the dialog, pointing to that file.  
  
- **[AbstractActivePlugInDialogXmlFile](2017-API-dlibrary.dialog_custom.AbstractActivePlugInDialogXmlFile)** <small></small>  
  
- **[AbstractChoiceControl](2017-API-dlibrary.dialog_custom.AbstractChoiceControl)** <small></small>  
  
- **[AbstractControl](2017-API-dlibrary.dialog_custom.AbstractControl)** <small></small>  
  
- **[AbstractDataContext](2017-API-dlibrary.dialog_custom.AbstractDataContext)** <small></small>  
  
- **[AbstractFieldControl](2017-API-dlibrary.dialog_custom.AbstractFieldControl)** <small></small>  
  
- **[AbstractGroupControl](2017-API-dlibrary.dialog_custom.AbstractGroupControl)** <small></small>  
  
- **[AbstractListControl](2017-API-dlibrary.dialog_custom.AbstractListControl)** <small></small>  
  
- **[Align](2017-API-dlibrary.dialog_custom.Align)** <small>Decorator to set how a control will be aligned.</small>  
  
- **[AlignEdgeEnum](2017-API-dlibrary.dialog_custom.AlignEdgeEnum)** <small></small>  
  
- **[AlignFactory](2017-API-dlibrary.dialog_custom.AlignFactory)** <small></small>  
  
- **[AlignMode](2017-API-dlibrary.dialog_custom.AlignMode)** <small></small>  
  
- **[Button](2017-API-dlibrary.dialog_custom.Button)** <small></small>  
  
- **[CheckBox](2017-API-dlibrary.dialog_custom.CheckBox)** <small></small>  
  
- **[Column](2017-API-dlibrary.dialog_custom.Column)** <small></small>  
  
- **[ControlFactory](2017-API-dlibrary.dialog_custom.ControlFactory)** <small></small>  
  
- **[ControlTypeEnum](2017-API-dlibrary.dialog_custom.ControlTypeEnum)** <small></small>  
  
- **[Dialog](2017-API-dlibrary.dialog_custom.Dialog)** <small></small>  
  
- **[DisplayTypeEnum](2017-API-dlibrary.dialog_custom.DisplayTypeEnum)** <small></small>  
  
- **[EditText](2017-API-dlibrary.dialog_custom.EditText)** <small></small>  
  
- **[GroupBox](2017-API-dlibrary.dialog_custom.GroupBox)** <small></small>  
  
- **[Layout](2017-API-dlibrary.dialog_custom.Layout)** <small></small>  
  
- **[ListBox](2017-API-dlibrary.dialog_custom.ListBox)** <small></small>  
  
- **[ListBrowser](2017-API-dlibrary.dialog_custom.ListBrowser)** <small></small>  
  
- **[PullDownMenu](2017-API-dlibrary.dialog_custom.PullDownMenu)** <small></small>  
  
- **[ResourcePullDownMenu](2017-API-dlibrary.dialog_custom.ResourcePullDownMenu)** <small></small>  
  
- **[Separator](2017-API-dlibrary.dialog_custom.Separator)** <small></small>  
  
- **[StaticText](2017-API-dlibrary.dialog_custom.StaticText)** <small></small>  
  
- **[TabControl](2017-API-dlibrary.dialog_custom.TabControl)** <small></small>  
  
- **[TabPane](2017-API-dlibrary.dialog_custom.TabPane)** <small></small>  
  
- **[TextAlignEnum](2017-API-dlibrary.dialog_custom.TextAlignEnum)** <small></small>  
  
- **[TextStyleEnum](2017-API-dlibrary.dialog_custom.TextStyleEnum)** <small></small>  
  

---

## <small>dlibrary.</small>dialog_predefined  
  
> Used for predefined dialogs. Also for use by other modules.  
  
- **[Alert](2017-API-dlibrary.dialog_predefined.Alert)** <small></small>  
  
- **[AlertType](2017-API-dlibrary.dialog_predefined.AlertType)** <small></small>  
  
- **[NoLicenseAlert](2017-API-dlibrary.dialog_predefined.NoLicenseAlert)** <small></small>  
  
- **[OtherLicenseAlert](2017-API-dlibrary.dialog_predefined.OtherLicenseAlert)** <small></small>  
  
- **[PlugInFileFileNotFoundErrorAlert](2017-API-dlibrary.dialog_predefined.PlugInFileFileNotFoundErrorAlert)** <small></small>  
  
- **[PlugInFileOsErrorAlert](2017-API-dlibrary.dialog_predefined.PlugInFileOsErrorAlert)** <small></small>  
  
- **[PlugInFilePermissionErrorAlert](2017-API-dlibrary.dialog_predefined.PlugInFilePermissionErrorAlert)** <small></small>  
  
- **[PlugInFileVsExceptionAlert](2017-API-dlibrary.dialog_predefined.PlugInFileVsExceptionAlert)** <small></small>  
  

---

## <small>dlibrary.</small>document  
  
> Used for all document related stuff, like units, layers, resources, ....  
  
- **[AbstractResource](2017-API-dlibrary.document.AbstractResource)** <small>Class to represent a document resource.</small>  
  
- **[AbstractResourceList](2017-API-dlibrary.document.AbstractResourceList)** <small></small>  
  
- **[AbstractVectorFill](2017-API-dlibrary.document.AbstractVectorFill)** <small>Abstract base class for vector fills = fill resources.</small>  
  
- **[AbstractVectorLine](2017-API-dlibrary.document.AbstractVectorLine)** <small>Abstract base class for vector lines = line resources.</small>  
  
- **[Clazz](2017-API-dlibrary.document.Clazz)** <small>Class for working with class definitions.</small>  
  
- **[DataFieldTypeEnum](2017-API-dlibrary.document.DataFieldTypeEnum)** <small>Holds all data field type constants. There are for data records and worksheets, not for PIO field types.</small>  
  
- **[DesignLayer](2017-API-dlibrary.document.DesignLayer)** <small></small>  
  
- **[Document](2017-API-dlibrary.document.Document)** <small>Class to represent the active document.</small>  
  
- **[GradientVectorFill](2017-API-dlibrary.document.GradientVectorFill)** <small></small>  
  
- **[HatchVectorFill](2017-API-dlibrary.document.HatchVectorFill)** <small></small>  
  
- **[IAttributes](2017-API-dlibrary.document.IAttributes)** <small>Abstract interface for handling attributes.</small>  
  
- **[IClazzAttributes](2017-API-dlibrary.document.IClazzAttributes)** <small>Interface for handling class attributes.</small>  
  
- **[IDocumentAttributes](2017-API-dlibrary.document.IDocumentAttributes)** <small>Interface for handling document attributes.</small>  
  
- **[IRecords](2017-API-dlibrary.document.IRecords)** <small>Interface that handles attached records.</small>  
  
- **[ImageVectorFill](2017-API-dlibrary.document.ImageVectorFill)** <small></small>  
  
- **[Layer](2017-API-dlibrary.document.Layer)** <small></small>  
  
- **[LineStyle](2017-API-dlibrary.document.LineStyle)** <small></small>  
  
- **[PatternFillEnum](2017-API-dlibrary.document.PatternFillEnum)** <small>Holds the most important pattern fill indices in a human readable name.</small>  
  
- **[PioFieldTypeEnum](2017-API-dlibrary.document.PioFieldTypeEnum)** <small>Holds all data field type constants for PIO fields.</small>  
  
- **[Record](2017-API-dlibrary.document.Record)** <small>Class to represent a record instance, aka attached record.</small>  
  
- **[RecordDefinition](2017-API-dlibrary.document.RecordDefinition)** <small>Class to represent a record definition.</small>  
  
- **[RecordDefinitionResourceList](2017-API-dlibrary.document.RecordDefinitionResourceList)** <small></small>  
  
- **[RecordField](2017-API-dlibrary.document.RecordField)** <small>Class to handle record instance fields.</small>  
  
- **[ResourceFolder](2017-API-dlibrary.document.ResourceFolder)** <small>"Constants for all possible application resource folders.</small>  
  
- **[ResourceLocation](2017-API-dlibrary.document.ResourceLocation)** <small>"Constants that reflect where to get the asked resources from.</small>  
  
- **[SheetLayer](2017-API-dlibrary.document.SheetLayer)** <small></small>  
  
- **[SymbolDefinition](2017-API-dlibrary.document.SymbolDefinition)** <small>Class to represent a symbol definition.</small>  
  
- **[SymbolDefinitionResourceList](2017-API-dlibrary.document.SymbolDefinitionResourceList)** <small></small>  
  
- **[TileVectorFill](2017-API-dlibrary.document.TileVectorFill)** <small></small>  
  
- **[Units](2017-API-dlibrary.document.Units)** <small></small>  
  

---

## <small>dlibrary.</small>object  
  
> Used for all object related stuff, except for plug-in objects.  
  
- **[AbstractObject](2017-API-dlibrary.object.AbstractObject)** <small></small>  
  
- **[Attributes](2017-API-dlibrary.object.Attributes)** <small>We will use the object handle to get/set the attributes for it.</small>  
  
- **[DrawnObject](2017-API-dlibrary.object.DrawnObject)** <small>You can use this wrapper for objects that aren't yet in this library.</small>  
  
- **[Group](2017-API-dlibrary.object.Group)** <small></small>  
  
- **[IObjectAttributes](2017-API-dlibrary.object.IObjectAttributes)** <small>Interface that handles object attributes.</small>  
  
- **[IObjectHandle](2017-API-dlibrary.object.IObjectHandle)** <small>Abstract interface to define the object handle field that all object interfaces need.</small>  
  
- **[IObjectOrder](2017-API-dlibrary.object.IObjectOrder)** <small>Interface that handles object stacking order.</small>  
  
- **[Line](2017-API-dlibrary.object.Line)** <small></small>  
  
- **[Locus](2017-API-dlibrary.object.Locus)** <small></small>  
  
- **[PluginObject](2017-API-dlibrary.object.PluginObject)** <small>Wrapper for custom plugin objects.</small>  
  
- **[Polygon](2017-API-dlibrary.object.Polygon)** <small></small>  
  
- **[Rectangle](2017-API-dlibrary.object.Rectangle)** <small>Class that represents a rectangle object.</small>  
  
- **[Symbol](2017-API-dlibrary.object.Symbol)** <small></small>  
  
- **[SymbolScalingEnum](2017-API-dlibrary.object.SymbolScalingEnum)** <small>Holds all possible scaling options for symbol instances.</small>  
  
- **[Text](2017-API-dlibrary.object.Text)** <small></small>  
  
- **[TextHorizontalAlignmentEnum](2017-API-dlibrary.object.TextHorizontalAlignmentEnum)** <small></small>  
  
- **[TextVerticalAlignmentEnum](2017-API-dlibrary.object.TextVerticalAlignmentEnum)** <small></small>  
  
- **[Viewport](2017-API-dlibrary.object.Viewport)** <small></small>  
  

---

## <small>dlibrary.</small>object_base  
  
> Used for all base stuff concerning objects, which are also resources, class definitions, etc....  
  
- **[AbstractKeyedObject](2017-API-dlibrary.object_base.AbstractKeyedObject)** <small>Base class for all objects, which will hold the identifiers for a VW object: handle and/or name.</small>  
  
- **[ObjectRepository](2017-API-dlibrary.object_base.ObjectRepository)** <small>Singleton to get our objects (wrappers) based on the handle or name, which are identifiers for VW.</small>  
  
- **[ObjectTypeEnum](2017-API-dlibrary.object_base.ObjectTypeEnum)** <small>Holds all object type constants in human readable/understandable names.</small>  
  

---

## <small>dlibrary.</small>utility  
  
> Used for all other, utility, stuff that can't be placed in one of the other modules.  
  
- **[AbstractObservableWithDependencies](2017-API-dlibrary.utility.AbstractObservableWithDependencies)** <small></small>  
  
- **[AbstractPropertyClassDecorator](2017-API-dlibrary.utility.AbstractPropertyClassDecorator)** <small>Abstract base class for class decorators which adds a property to the class.</small>  
  
- **[AbstractViewModel](2017-API-dlibrary.utility.AbstractViewModel)** <small></small>  
  
- **[AbstractXmlFile](2017-API-dlibrary.utility.AbstractXmlFile)** <small>Class used for setting up files with properties through decorators. This way, plugins can decide how their xml</small>  
  
- **[Convert](2017-API-dlibrary.utility.Convert)** <small></small>  
  
- **[Event](2017-API-dlibrary.utility.Event)** <small></small>  
  
- **[If](2017-API-dlibrary.utility.If)** <small>Decorator for conditionally apply the given decorator.</small>  
  
- **[LinkedObservableField](2017-API-dlibrary.utility.LinkedObservableField)** <small></small>  
  
- **[LinkedObservableList](2017-API-dlibrary.utility.LinkedObservableList)** <small></small>  
  
- **[Math](2017-API-dlibrary.utility.Math)** <small></small>  
  
- **[ObservableCommand](2017-API-dlibrary.utility.ObservableCommand)** <small></small>  
  
- **[ObservableField](2017-API-dlibrary.utility.ObservableField)** <small></small>  
  
- **[ObservableList](2017-API-dlibrary.utility.ObservableList)** <small></small>  
  
- **[ObservableMethod](2017-API-dlibrary.utility.ObservableMethod)** <small></small>  
  
- **[OnErrorDoAndRetry](2017-API-dlibrary.utility.OnErrorDoAndRetry)** <small>Decorator for lazy-initialization, as an exception can occur because of missing stuff.</small>  
  
- **[SingletonABCMeta](2017-API-dlibrary.utility.SingletonABCMeta)** <small>For singletons that are derived from abstract classes.</small>  
  
- **[SingletonMeta](2017-API-dlibrary.utility.SingletonMeta)** <small></small>  
  
- **[VSException](2017-API-dlibrary.utility.VSException)** <small></small>  
  
- **[ViewModelList](2017-API-dlibrary.utility.ViewModelList)** <small></small>  
  
- **[XmlDict](2017-API-dlibrary.utility.XmlDict)** <small></small>  
  
- **[XmlFileDefaults](2017-API-dlibrary.utility.XmlFileDefaults)** <small>Decorator to specify default values for items, so they can be applied if no value is present.</small>  
  
- **[XmlFileLists](2017-API-dlibrary.utility.XmlFileLists)** <small>Decorator to correct the contents of an xml file, so that we got actual lists where we expect them.</small>  
  
- **[XmlFileVersioning](2017-API-dlibrary.utility.XmlFileVersioning)** <small>Decorator to facilitate xml file versioning and to convert to the latest version if needed.</small>  
  

---

## <small>dlibrary.</small>vectorworks  
  
> Module for all Vectorworks related stuff, like settings and active plugin features.  
  
- **[AbstractActivePluginParameters](2017-API-dlibrary.vectorworks.AbstractActivePluginParameters)** <small>Abstract base class to easily work with the plugin parameters.</small>  
  
- **[AbstractResetArgs](2017-API-dlibrary.vectorworks.AbstractResetArgs)** <small>Abstract base class for reset arguments.</small>  
  
- **[AbstractWidget](2017-API-dlibrary.vectorworks.AbstractWidget)** <small>Abstract base class for object info-pallet widgets.</small>  
  
- **[ActivePlugin](2017-API-dlibrary.vectorworks.ActivePlugin)** <small>Singleton to represent the currently executing plugin, hence 'active'.</small>  
  
- **[ActivePluginDoubleClickBehaviour](2017-API-dlibrary.vectorworks.ActivePluginDoubleClickBehaviour)** <small>Decorator to set the double click behaviour for an event-enabled plug-in.</small>  
  
- **[ActivePluginEventEnum](2017-API-dlibrary.vectorworks.ActivePluginEventEnum)** <small>Enum to identify the possible plugin events.</small>  
  
- **[ActivePluginFontStyleEnabled](2017-API-dlibrary.vectorworks.ActivePluginFontStyleEnabled)** <small>Decorator for setting the plugin font style enabled.</small>  
  
- **[ActivePluginInfoPallet](2017-API-dlibrary.vectorworks.ActivePluginInfoPallet)** <small>Decorator for setting the object info-pallet for an event-enabled plugin.</small>  
  
- **[ButtonWidget](2017-API-dlibrary.vectorworks.ButtonWidget)** <small>Represents a button on the object info-pallet.</small>  
  
- **[ClearScriptMessage](2017-API-dlibrary.vectorworks.ClearScriptMessage)** <small>Decorator to clear the floating Vectorworks message, before or after the decorated function execution.</small>  
  
- **[CorrectVsFilepath](2017-API-dlibrary.vectorworks.CorrectVsFilepath)** <small>Decorator to correct file paths from old vs calls that use HFS paths on MacOS.</small>  
  
- **[CreationResetArgs](2017-API-dlibrary.vectorworks.CreationResetArgs)** <small>Reset arguments for when the reset happened because of creation.</small>  
  
- **[DoubleClickBehaviourEnum](2017-API-dlibrary.vectorworks.DoubleClickBehaviourEnum)** <small>Enum for the available options of the double click behaviour for the plugin.</small>  
  
- **[EmptyResetArgs](2017-API-dlibrary.vectorworks.EmptyResetArgs)** <small>Reset arguments for when they are something else then available here.</small>  
  
- **[OnActivePluginEvent](2017-API-dlibrary.vectorworks.OnActivePluginEvent)** <small>Decorator for setting an event callback for an event-enabled plugin.</small>  
  
- **[OnActivePluginReset](2017-API-dlibrary.vectorworks.OnActivePluginReset)** <small>Decorator for setting a reset callback with reset args for an event-enabled plugin.</small>  
  
- **[ParameterChangeResetArgs](2017-API-dlibrary.vectorworks.ParameterChangeResetArgs)** <small>Reset arguments for when the reset happened because of a parameter change.</small>  
  
- **[ParameterWidget](2017-API-dlibrary.vectorworks.ParameterWidget)** <small>Represents a widget for the given parameter, VW will use the correct type automatically.</small>  
  
- **[PlatformEnum](2017-API-dlibrary.vectorworks.PlatformEnum)** <small>Enum to identify the platform Vectorworks is running on.</small>  
  
- **[SeparatorWidget](2017-API-dlibrary.vectorworks.SeparatorWidget)** <small>Represents a separator on the object info-pallet. Great for grouping parameters.</small>  
  
- **[ShowScriptMessage](2017-API-dlibrary.vectorworks.ShowScriptMessage)** <small>Decorator to show a floating message or function result, before or after the decorated function execution.</small>  
  
- **[StaticTextWidget](2017-API-dlibrary.vectorworks.StaticTextWidget)** <small>Represents static text on the object info-pallet.</small>  
  
- **[Vectorworks](2017-API-dlibrary.vectorworks.Vectorworks)** <small>Singleton to represent the running Vectorworks instance.</small>  
  
- **[VectorworksSecurity](2017-API-dlibrary.vectorworks.VectorworksSecurity)** <small>Decorator to secure a function based on the user id and/or VW version running.</small>  
  
