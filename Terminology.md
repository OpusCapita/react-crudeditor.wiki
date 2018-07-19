### Logical Key

Field(s) and their value(s) constituting visible unique identifier of an entity instance. It may or may not be DB _Primary ID_.

### Operation

An actions to be perfomed on a button click (or menu item in Split button dropdown). There are three kinds of operations:
- **Standard** - predefined operation performed on an instance and (optionally) changing view name/state. Its handler is defined inside CRUD Editor. Standard operations IDs:
  - "delete"
  - "edit"
  - "save"
  - "saveAndNext"
  - "saveAndNew"
  - "show"

- **Custom** - an operation for navigation inside CRUD Editor. Its handler must be a pure function returning either nothing or new view name/state. Custom operations are defined in [[Model Definition]]'s **ui.operations** property. 

  _Important_: Before moving into a new view/state a user is warned about unsaved changes (if any) with confirmation dialog - so the transition may be cancelled.

- **External** - an operation for navigating out of CRUD Editor. Its handler is not a pure function because it has side effects and returns nothing. The handler is defined by an application as a callback function passed to [[externalOperations|Editor component#externaloperations]]. 

  _Important_: All unsaved Editor data gets lost if the handler changes window.location or view name/state.

### Persistent Field
Entity attribute stored on server and returned as instance property by api.get() and api.search() calls. CRUD Editor does not necessarily knows about and works with all persistent fields, but only those listed in [[Model Definition]]'s **model.fields**.

### Composite Field
In contrast to a [Persistent field](#persistent-field), composite field is not stored on server and represents some combination of Persistent fields. It is only used for displaying an entity instance in Search Result listing.

### Store State
[[Redux store]] state of CRUD Editor. It must be serializable.

### Editor State
CRUD Editor state which may be saved and later restored by e.g. an application. It is a subset of Store State and contains information about active View [[Name|Editor component#viewname]]/[[State|Editor component#viewstate]]. See _EditorComponent_ [[onTransition|Editor component#ontransition]] for Editor State structure.

### Field Type
Field classification, "string" by default. There are [[standard types|Model definition#default-fieldinputcomponents]] as well as custom. A custom type can be any string, ex. "collection", "com.jcatalog.core.DateRange", etc. 

There are [[default React Components|Model definition#embedded-fieldinputcomponents]] for displaying fields of standard types. Rendering of custom types fields requires specifying custom React Components (see [[FieldInputComponent|Model definition#fieldinputcomponent]] and [[FieldRenderComponent|Model definition#fieldrendercomponent]]) in [[Model Definition]]'s **ui.search**, **ui.create**, **ui.edit** and **ui.show**. 

_Field Type_ has nothing to do with JavaScript types and defines a structure of any serializable data. By convention, **null** is considered to be _empty value_ for any _Field Type_. 

Field Types are defined in [[Model Definition]]'s **model.fields**.

### UI Type
Value conversion is necessary for communication with a React Component rendering the field. Every field value is formated from its [Field Type](#field-type) to appropriate UI Type before sending to a React Component, and parsed from the UI Type back to its Field Type after the React Component modifies the value and returns it in onChange event handler. 

_UI Type_ has nothing to do with JavaScript types and defines a structure of any serializable data. By convention, **null** is considered to be _empty value_ for any _UI Type_. Thus any React Components displaying a field must have embedded empty value concept and be able to deal with null. 

UI Types are defined in **render.value.type** of **searchableFields** and **formLayout** (see [[Model Definition]]'s **ui.search**, **ui.create**, **ui.edit** and **ui.show**)

### Instance
An object CRUD operations are performed upon. Each instance has three different representations in CRUD Editor:
- **Persistent Instance** - an instance as stored on server.
- **Form Instance** - an instance as displayed in Search/Create/Show/Edit Form. It is distinct from Persistent Instance when a user modified the instance but has not saved changes yet.
- <a id="formatted-instance"><b>Formatted Instance</b></a> - Form Instance with field values formatted to [UI Type](#ui-type).