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
