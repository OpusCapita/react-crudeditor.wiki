### Object Structure

Complete example of the model configuration file: [contracts model](https://github.com/OpusCapita/react-crudeditor/blob/master/src/demo/models/contracts/index.js).

Model Definition is an object describing an entity. It has the following shallow structure:

```javascript
const modelDefinition = {
  model: {
    name,
    fields,
    validate,
    translations
  },
  permissions: {
    crudOperations
  },
  api: {
    get,
    search,
    delete,
    create,
    update
  },
  ui: {
    search: () => ({ searchableFields, resultFields }),
    create: { defaultNewInstance, formLayout },
    edit: { formLayout },
    show: { formLayout },
    instanceLabel,
    customOperations,
    spinner
  }
}
```

<details><summary><code>modelDefinition.model.name</code></summary>

A required string (usually singular entity name), like `"contract"` or `"vehicle"`.

---
</details>

<details><summary><a id="modeldefinition-model-fields"><code>modelDefinition.model.fields</code></a></summary>

A required object describing model fields.

```javascript
{
  <field name>: {

    /*
     * At least one field must have "unique" property set to true.
     */
    ?unique: <boolean, whether the field is a part of Logical Key, false by default>,

    ?type: <string, field type (see corresponding "Terminology" section)>,

    /*
     * Constraints for field validation.
     * Their allowed set and tuning parameters of each constraint depend on field type.
     * Constraints are usually called after field input's "onBlur" event
     * and before saving instance modifications.
     */
    ?constraints: {
      ?max: <number|date, max length for strings or max value for dates/numbers>,
      ?min: <number|date, min length for strings or min value for dates/numbers>,
      ?required: <boolean, whether the field value can be empty>,
      ?email: <boolean>,
      ?matches: <regexp>,
      ?url: <boolean>,

      /*
       * Custom field-validator returning boolean true in case of successful validation,
       * or throwing an array of errors (or single error object) if validation failed.
       */
      ?validate(<serializable, field value>, <object, entity instance>) {
        ...
        throw [<Field Validation Error>, ...];
        ...
        return true;
      }
    }
  },
  ...
}
```

---
</details>

<details><summary><code>modelDefinition.model.translations</code></summary>

An optional object with translations for labels/messages defined in the model. Its shape should correspond to preferred format for <a href="https://github.com/OpusCapita/i18n">@opuscapita/i18n<a> library.

Translation keys convention:

Translation Target | Translation Key | Default translation
---|---|---
Model name (shown in the header) | `"model.name"` | `"model.name"`
Model tab label | `"model.tab.<tab name>.label"` | `titleCase("<tab name>")`
Model section label | `"model.section.<section name>.label"` | `titleCase("<section name>")`
Model field label | `"model.field.<field name>.label"` | `titleCase("<field name>")`
Model field hint | `"model.field.<field name>.hint"` | -
Model field tooltip | `"model.field.<field name>.tooltip"` | -
Custom [Field Validation Error](#parsing-error-and-fieldinstance-validation-error) | `"model.field.<field name>.error.<error id>"` | `error.message \|\| error.id`
[Instance Validation Error](#parsing-error-and-fieldinstance-validation-error) | `"model.error.<error id>"` | `error.message \|\| <built-in error message>`

**titleCase()** converts its arugment from camelcase to titlecase, ex. `titleCase("maxOrderValue") === "Max Order Value"`.

[React context](https://reactjs.org/docs/context.html) *must* have `i18n` property with [I18nManager](https://github.com/OpusCapita/i18n) as its value.

---
</details>

<details><summary><code>modelDefinition.permissions.crudOperations</code></summary>

A required object setting permissions for CRUD operations.

```javascript
{
  ?create: <boolean|function>, // false by default
  ?edit: <boolean|function>, // false by default
  ?delete: <boolean|function>, // false by default
  ?view: <boolean|function>, // false by default
}
```

At least one property must be set to `true` or defined as a function.

In case of a boolean, a permission sets editor-wise user permission for a specific operation, ex.

```javascript
{
  create: true,
  delete: false,
  ...
}
```

In case of a function, a permission operates in two modes, depending on a number of function arguments:

Mode name | Function arguments | Function return value 
---|---|---
global | - | sets editor-wise user permission for a specific operation
per-instance | `<object, entity instance>` | sets instance-wise user permission for a specific operation

Editor-wise permission is checked before instance-wise one, therefore if **global** premission is `false` then **per-instance** permission is ignored.

If specified, `edit` and `delete` permission defined as a function *must* operate in both **global** and **per-instance** mode.

If specified, `create` and `view` permission defined as a function *must* operate in **global** mode only.

An example for functions:

```javascript
{
  create: () => {
    ...
    return <boolean>; // editor-wise permission.
  },
  delete: ({ instance } = {}) => {
    if (instance) {
      // The function is called in "per-instance" mode.
      ...
      return <boolean>; // instance-wise permission.
    } else {
      // The function is called in "global" mode.
      ...
      return <boolean>; // editor-wise permission.
    }
  },
  ...
}
```

---
</details>

<details><summary><code>modelDefinition.api.get</code></summary>

A required async function which gets an entity instance by its Logical Key (usually id).

```javascript
function({
  instance: <object, an entity instance with at least Logical Key fields>
}) {
  ...
  return <promise>;
}
```

The promise
- resolves with the entity instance containing all of its fields

    ```javascript
    {
      <field name>: <serializable, field value>,
      ...
    }
    ```

- or rejects with an error

    ```javascript
    {
      code: <whole number, error code>,
      ?payload: <any, structure is defined by error code>
    }
    ```

---
</details>

<details><summary><a id="modeldefinition-api-search"><code>modelDefinition.api.search</code></a></summary>

A required async function which searches for entity instances by a criteria.

```javascript
function({
  ?filter: {
    <field name>: <serializable, filter value for the field>,
    ...
  },
  ?sort: <string, sort field name>,
  ?order: <"asc"|"desc", sort order>,
  ?max: <natural number, search result limit>,
  ?offset: <whole number, search result offset>
}) {
  ...
  return <promise>;
}
```

The promise
- resolves with an object containing information about entity instances satisfying the criteria

    ```javascript
    {
      instances: [{
        <field name>: <serializable, field value>,
        ...
      }, ...],
      totalCount: <whole number, total number of filtered entity instances>
    }
    ```

- or rejects with an error

    ```javascript
    {
      code: <whole number, error code>,
      ?payload: <any, structure is defined by error code>
    }
    ```

---
</details>

<details><summary><code>modelDefinition.api.delete</code></summary>

A required async function which deletes entity instances by their Logical Keys (usually ids).

```javascript
function({
  instances: <array[object], entity instances with at least Logical Key fields>
}) {
  ...
  return <promise>;
}
```

The promise
- resolves with an object containing information about deleted entities. In case of a failure deleting one or more instances, an optional `errors` property may be specified with an array of error objects. If error object format corresponds to Instance Validation Error, appropriately translated messages are displayed as Notifications. Errors array length may be different from the number of instances failed to be deleted.

    ```javascript
    {
      count: <whole number, how many entity instances where actually deleted>,
      ?errors: [<object>, ...]
    }
    ```

- or rejects with an error

    ```javascript
    {
      code: <whole number, error code>,
      ?payload: <any, structure is defined by error code>
    }
    ```

---
</details>

<details><summary><code>modelDefinition.api.create</code></summary>

A required async function which creates an entity instance.

```javascript
function({
  instance: {
    <field name>: <serializable, field value>,
    ...
  }
}) {
  ...
   return <promise>;
}
```

The promise
- resolves with the entity instance as created on server-side

    ```javascript
    {
      <field name>: <serializable, field value>,
      ...
    }
    ```

- or rejects with an error

    ```javascript
    {
      code: <whole number, error code>,
      ?payload: <any, structure is defined by error code>
    }
    ```

---
</details>

<details><summary><code>modelDefinition.api.update</code></summary>

A required async function which modifies an existing entity instance.

```javascript
function({
  instance: {
    <field name>: <serializable, field value>,
    ...
  }
}) {
  ...
   return <promise>;
}
```

The promise
- resolves with the entity instance as modified on server-side

    ```javascript
    {
      <field name>: <serializable, field value>,
      ...
    }
    ```

- or rejects with an error

    ```javascript
    {
      code: <whole number, error code>,
      ?payload: <any, structure is defined by error code>
    }
    ```

---
</details>

<details><summary><code>modelDefinition.ui.search().searchableFields</code></summary>

An optional array of objects describing which [Persistent Fields](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#persistent-field) should be included in [search criteria](#modeldefinition-api-search).

By default, all [model.fields](#modeldefinition-model-fields) are used.

```
[{
  name: <string, persistent field name>,

  ?render: {
    component: <FieldInputComponent|string>,
    ?props: <object, the component props to overwrite defaults>,

    ?value: {
      ?propName: <string, a name of component prop with field value>,
      ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,

      ?converter: {
        format: value => <serializable>, // Field Type -> UI Type.
        parse: value => <serializable>  // UI Type -> Field Type or throw an error.

      }
    }
  }
}, ...]
```

* `render` has a default for a [Persistent Fields](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#persistent-field) of [standard Field Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#field-type):

    ```
    {
      component: <string, id of default FieldInputComponent for displaying the Field Type>,

      value: {
        propName: "value",
        type: <string, UI Type peculiar to the default FieldInputComponent>
      }
    }
    ```

    `render` has no default for a field of custom [Field Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#field-type), so it must be explicitly defined in such a case.

* `render.component` is either [Custom FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#custom-fieldinputcomponent) or string *id* of [Embedded FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#embedded-fieldinputcomponent).

* `render.value.type` is redundant for an [Embedded FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#embedded-fieldinputcomponent), because [UI Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#ui-type) it works with is already known to CRUD Editor. When omitted for [Custom FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#custom-fieldinputcomponent), [UI Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#ui-type) is considered to be unknown. In such a case

    1. either define converter,
    2. or unconverted (i.e. of Field Type) field value is sent to [FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#fieldinputcomponent) and [FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#fieldinputcomponent) is presupposed to return a value of [Field Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#field-type).

    `render.value.type` is ignored when custom `render.value.converter` is defined.

* `render.value.converter` is a custom converter which overwrites default converter, if any. There is a default converter when [Field Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#field-type) is known to CRUID Editor and

    1. component is [Embedded FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#embedded-fieldinputcomponent), or
    2. component is [Custom FieldInputComponent](https://github.com/OpusCapita/react-crudeditor/wiki/Embedded-Components#custom-fieldinputcomponent) and `render.value.type` with [UI Type](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#ui-type) is specified.

* `render.value.converter.parse` must throw an error if a value is invalid, i.e. cannot be converted to the Field Type.

---
</details>

<details><summary><code>modelDefinition.ui.search().resultFields</code></summary>

An optional array of objects describing which fields should be displayed in Search Result listing. Each object from the array
* either references [Persistent Field](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#persistent-field) name defined in [model.fields](#modeldefinition-model-fields),
* or defines [Composite Field](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#composite-field) name.

By default, all [model.fields](#modeldefinition-model-fields) are used.

```javascript
?resultFields: [{
  name: <string, persistent or composite field name>,
  ?sortable: <boolean, false by default>,
  ?sortByDefault: <boolean, false by default>,
  ?textAlignment: <"left"|"center"|"right">,
  ?component: <FieldRenderComponent>
}, ...]
```

Only one field may have `sortByDefault: true`.

<a id="fieldrendercomponent"><b>FieldRenderComponent</b></a> is a React component for rendering [Formatted Instance](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#formatted-instance)'s field value in Search Result listing.

Props:

Name | Type | Necessity | Default | Description
---|---|---|---|---
name | string | mandatory | - | Field name from the `resultFields` array.
instance | object | mandatory | - | Entity instance.

---
</details>

<details><summary><code>modelDefinition.ui.spinner</summary>

An optional React component to be displayed instead of built-in spinner.

---
</details>

<br/>
Model Definition deep structure:

```javascript
{
  model: {
    name: <string, usually singular entity name>,

    /*
     * Persistent fields CRUD Editor is interested in.
     */
    fields: {
      <field name>: {

        /*
         * At least one field must have "unique" property set to true.
         */
        ?unique: <boolean, whether the field is a part of Logical Key, false by default>,

        ?type: <string, field type (see corresponding "Terminology" section)>,

        /*
         * Constraints for field validation.
         * Their allowed set and tuning parameters of each constraint depend on field type.
         * Constraints are usually called after field input's "onBlur" event
         * and before saving instance modifications.
         */
        ?constraints: {
          ?max: <number|date, max length for strings or max value for dates/numbers>,
          ?min: <number|date, min length for strings or min value for dates/numbers>,
          ?required: <boolean, whether the field value can be empty>,
          ?email: <boolean>,
          ?matches: <regexp>,
          ?url: <boolean>,

          /*
           * Custom field-validator returning boolean true in case of successful validation,
           * or throwing an array of errors (or single error object) if validation failed.
           */
          ?validate(<serializable, field value>, <object, entity instance>) {
            ...
            throw [<Field Validation Error>, ...];
            ...
            return true;
          }
        }
      },
      ...
    },

    /*
     * Custom instance-validator, usually called after "Submit" button press
     * but before sending the instance to the server for save/modify.
     * Field-validation is done upon all fields just before calling the instance-validator.
     * The function returns boolean true in case of successful validation,
     * or throws an array of error (or single error object) if validation failed.
     * The function may also be asyncronous and return a promise.
     */
    ?validate({
      persistentInstnace: <object, entity instance as saved on server, null for Create View>,
      formInstnace: <object, entity instance as displayed in the View>,
      viewName: <string, View name>,  // See EditorComponent props.view.name
    }) {
      ...
      throw [<Instance Validation Error>, ...];
      ...
      return true;
    },

    translations: <object, i18n translations> // See "i18n tranlations" section.
  },

  permissions: {
    crudOperations: {
      ?create: <boolean, false by default>,
      ?edit: <boolean, false by default>,
      ?delete: <boolean, false by default>,
      ?view: <boolean, false by default>
    }
  },

  /*
   * Methods for async operations.
   * Each method returns a promise.  In case of failure it rejects to
   * {
   *   code: <whole number, error code>,
   *   ?payload: <any, structure is defined by error code>
   * }
   */
  api: {
    /*
     * get single entity instance by its Logical Key.
     */
    async get: function({
      instance: <object, an entity instance with at least Logical Key fields>
    }) {
      ...
      return {
        <field name>: <serializable, field value>,
        ...
      };
    },

    /*
     * search for entity instances by a criteria.
     */
    async search: function({
      ?filter: {
        <field name>: <serializable, filter value for the field>,
        ...
      },
      ?sort: <string, sort field name>,
      ?order: <"asc"|"desc", sort order>,
      ?max: <natural number, search result limit>,
      ?offset: <whole number, search result offset>
    }) {
      ...
      return {
        instances: [{
          <field name>: <serializable, field value>,
          ...
        }, ...],
        totalCount: <whole number, total number of filtered entity instances>
      };
    },

    /*
     * delete entity instances transactionally by their Logical Keys.
     */
    async delete: function({
      instances: <array[object], entity instances with at least Logical Key fields>
    }) {
      return {
        count: <whole number, how many entity instances where actually deleted>
      };
    },

    /*
     * create new entity instance and return its actial server copy.
     */
    async create: function({
      instance: {
        <field name>: <serializable, field value>,
        ...
      }
    }) {
      ...
      return {
        <field name>: <serializable, field value>,
        ...
      };
    },

    /*
     * update existing entity instance and return its actial server copy.
     */
    async update: function({
      instance: {
        <field name>: <serializable, field value>,
        ...
      }
    }) {
      ...
      return {
        <field name>: <serializable, field value>,
        ...
      };
    }
  },

  ?ui: {
    ?Spinner: <function, React component to be displayed instead of built-in spinner>,

    ?search: function() {
      ...
      return {
        /*
         * Only Persistent fields from model.fields are allowed.
         * By default, all Persistent fields from model.fields
         * are used for building search criteria.
         */
        ?searchableFields: [{
          name: <string, persistent field name>,

          /*
           * There is no default "render" property for a field of custom Field Type
           * => "render" property must be explicitly defined in such a case.
           *
           * Default "render" property for a field of standard Field Type:
           * {
           *   component: <string, id of default FieldInputComponent for displaying the Field Type>,
           *
           *   value: {
           *     propName: "value",
           *     type: <string, UI Type peculiar to the default FieldInputComponent>
           *   }
           * }
           */
          ?render: {

            /*
             * Either custom FieldInputComponent (see corresponding subheading)
             * or id of embedded FieldInputComponent.
             */
            component: <FieldInputComponent|string>,

            ?props: <object, the component props to overwrite defaults>,
            ?value: {
              ?propName: <string, a name of component prop with field value>,

              /*
               * Redundant for an embedded FieldInputComponent,
               * because UI Type it works with is already known to CRUD Editor.
               *
               * When omitted for custom FieldInputComponent, UI Type is considered to be unknown.
               * In such a case:
               * 1. either define converter,
               * 2. or unconverted (i.e. of Field Type) field value is sent to FieldInputComponent and
               *    FieldInputComponent is presupposed to return a value of Field Type.
               *
               * Ignored when custom "converter" is defined.
               */
              ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,

              /*
               * Custom converter which overwrites default converter, if any.
               *
               * There is a default converter when Field Type is known to CRUID Editor and
               * 1. component is embedded FieldInputComponent, or
               * 2. component is custom FieldInputComponent and "type" with UI Type is specified.
               */
              ?converter: {

                /*
                 * Field Type to UI Typer converter.
                 */
                format(value) {
                  ...
                  return <serializable>;
                }

                /*
                 * UI Type to Field Type converter.
                 * An error must be thrown if a value is invalid, i.e. cannot be converted to the Field Type.
                 */
                parse(value) {
                  ...
                  return <serializable>;
                }
              }
            }
          }
        }, ...],

        /*
         * Both persistent and composite fields are allowed.
         * By default, all Persistent fields from model.fields are used in result listing.
         * Only one field may have "sortByDefault" set to true.
         */
        ?resultFields: [{
          name: <string, persistent or composite field name>,
          ?sortable: <boolean, false by default>,
          ?sortByDefault: <boolean, false by default>,
          ?textAlignment: <"left"|"center"|"right">,
          ?component: <FieldRenderComponent>  // see "FieldRenderComponent" subheading.
        }, ...],

        /*
         * Configuration for Standard Operations (see corresponding Terminology section).
         * NOTE: only "delete" can be configured now.
         */
        ?standardOperations: {
          <name, stadard operation ID>: <object, entity instance> => {
            ...
            return {
              ?disabled: <boolean, false by default>
            };
          },
          ...
        }
      };
    },

    /*
     * Generate label for entity instance description.
     * Default is instance._objectLabel
     */
    ?instanceLabel(<object, entity instance>) {
      ...
      return <string, entity instance description>;
    },

    ?create: {

      /*
       * Generate and return an entity instance with predefined field values.
       * The instance is not persistent.
       */
      ?defaultNewInstance: function(<object, "search" View State>) {
        ...
        return <object, entity instance>;
      },

      /*
       * tab(), section() and field() may be replaced with false/undefined/null which are ignored.
       *
       * See "TabFormComponent" and "FieldInputComponent" subheading for React components props.
       *
       * If formLayout is not specified, create/edit/show View does not have any tabs/sections
       * and displays all fields from the model. The following fields are read-only in such case:
       * -- all fields in Show view,
       * -- Logical Key fields in Edit view.
       */
      ?formLayout: ({ tab, section, field }) => instance => {
        ...
        return [
          ?tab(
            {
              name: <string, tab name>,
              ?disabled: <boolean, false by default>,
              ?component: <function, TabFormComponent>,
              ?columns: <number, 1 by default>
            },
            ?section(
              { name: <string, section name>, ?columns: <number, columns in parent tab by default> },
              ?field({
                name: <string, field name>,
                ?readOnly: <boolean, false by default>,
                ?render: { // see "searchableFields" above for detailed explanation.
                  component: <FieldInputComponent|string>,
                  ?props: <object, the component props to overwrite defaults>,
                  ?value: {
                    ?propName: <string, a name of component prop with field value, "value" by default>,
                    ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,
                    ?converter: { format, parse }
                  }
                },
                ?validate(<serializable, field value>, <object, entity instance>) { // Field-validator.
                  ...
                  throw [<Instance Validation Error>, ...];
                  ...
                  return true;
                }
              }),
              ?field({
                name: <string, field name>,
                ?readOnly: <boolean, false by default>,
                ?render: { // see "searchableFields" above for detailed explanation.
                  component: <FieldInputComponent|string>,
                  ?props: <object, the component props to overwrite defaults>,
                  ?value: {
                    ?propName: <string, a name of Component prop with field value, "value" by default>,
                    ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,
                    ?converter: { format, parse }
                  },
                  ?validate(<serializable, field value>, <object, entity instance>) { // Field-validator.
                    ...
                    throw [<Instance Validation Error>, ...];
                    ...
                    return true;
                  }
                }
              }),
              ...
            ),
            ?field({
              name: <string, field name>,
              ?readOnly: <boolean, false by default>,
              ?render: { // see "searchableFields" above for detailed explanation.
                component: <FieldInputComponent|string>,
                ?props: <object, the component props to overwrite defaults>,
                ?value: {
                  ?propName: <string, a name of Component prop with field value, "value" by default>,
                  ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,
                  ?converter: { format, parse }
                }
              },
              ?validate(<serializable, field value>, <object, entity instance>) { // Field-validator.
                ...
                throw [<Instance Validation Error>, ...];
                ...
                return true;
              }
            }),
            ...
          )
          ?section({ name: <string, section name> },
            ?field({
              name: <string, field name>,
              ?readOnly: <boolean, false by default>,
              ?render: { // see "searchableFields" above for detailed explanation.
                component: <FieldInputComponent|string>,
                ?props: <object, the component props to overwrite defaults>,
                ?value: {
                  ?propName: <string, a name of Component prop with field value, "value" by default>,
                  ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,
                  ?converter: { format, parse }
                }
              }
              ?validate(<serializable, field value>, <object, entity instance>) { // Field-validator.
                ...
                throw [<Instance Validation Error>, ...];
                ...
                return true;
              }
            }),
            ...
          ),
          ?field({
            name: <string, field name>,
            ?readOnly: <boolean, false by default>,
            ?render: { // see "searchableFields" above for detailed explanation.
              component: <FieldInputComponent|string>,
              ?props: <object, the component props to overwrite defaults>,
              ?value: {
                ?propName: <string, a name of Component prop with field value, "value" by default>,
                ?type: <string, embedded UI Type (see corresponding "Terminology" section)>,
                ?converter: { format, parse }
              }
            }
            ?validate(<serializable, field value>, <object, entity instance>) { // Field-validator.
              ...
              throw [<Instance Validation Error>, ...];
              ...
              return true;
            }
          }),
          ...
        ]
      },

      /*
       * Configuration for Standard Operations (see corresponding Terminology section).
       * NOTE: nothing can be configured now.
       */
      ?standardOperations: {
        <name, stadard operation ID>: <object, entity instance> => {
          ...
          return {
            ?disabled: <boolean, false by default>
          };
        },
        ...
      }
    },

    ?edit: {
      ?formLayout: <function>  // see ui.create.formLayout for details

      /*
       * Configuration for Standard Operations (see corresponding Terminology section).
       * NOTE: only "delete" can be configured now.
       */
      ?standardOperations: {
        <name, stadard operation ID>: <object, entity instance> => {
          ...
          return {
            ?disabled: <boolean, false by default>
          };
        },
        ...
      }
    },

    ?show: {
      ?formLayout: <function>  // see ui.create.formLayout for details

      /*
       * Configuration for Standard Operations (see corresponding Terminology section).
       * NOTE: nothing can be configured now.
       */
      ?standardOperations: {
        <name, stadard operation ID>: <object, entity instance> => {
          ...
          return {
            ?disabled: <boolean, false by default>
          };
        },
        ...
      }
    },


    /*
     * Views in addition to standard ones.
     * TODO
     */
    ?customViews: {
      <view name>: <ViewComponent>,  // see "ViewComponent" subheading.
      ...
    },

    /*
     * Custom operations available in CRUD Editor.
     * No arguments are passed to the method in Create View
     * since it does not have persistent instance.
     */
    ?customOperations: function(<object, entity persistent instance> ) {
      ...
      return [{

        /*
         * handler() is called at operation button render, not after button press
         * => handler() must be a pure function.
         * If handler() returns undefined, the button is displayed as disabled;
         * otherwise view's name/state are saved and get redirected to only after the button press.
         * When the button gets pressed and there are unsaved changes, Confirmation Dialog is called.
         *
         * Disabling the button by appropriate ui() return value
         * prevents handler from been called at operation button render.
         */
        handler() {
          ...
          // return value is either undefined or view name/state.
          return {
            name: <string, View Name>,
            ?state: <object, View State, empty object by default>
          };
        },
        ui({
          name: <string, View name>,  // See EditorComponent props.view.name
          state: <object, Full View State>  // See EditorComponent props.view.state
        }) {
          return {
            title() {
              ...
              return <string, custom operation translated title>,
            },

            ?show: <boolean, true by default>,
            ?disabled: <boolean, false by default>,

            /*
             * whether the operation has own dedicated button (false)
             * or it is to be placed in a dropdown of a previous button (true).
             * A previous button is either previous custom operation with "dropdown" set to false
             * OR (for Search View) "Edit" button if there is no such custom operation.
             */
            ?dropdown: <boolean, true by default>,

            /*
             * React Element or string name of an icon to be displayed inside a button, ex. "trash", "edit";
             * see full list at
             * http://getbootstrap.com/components/#glyphicons
             */
            ?icon: <string|element>
          };
        }
      }, ...]
    }
  }
}
```

## FieldInputComponent

Custom React Component for rendering [[Formatted Instance|Terminology#instance]]'s field in Search Form or Create/Edit/Show Form.

Props:

Name | Type | Necessity | Default | Description
---|---|---|---|---
readOnly | boolean | optional | false | Whether field value can be changed
value | serializable | mandatory | - | [[Persistent field|Terminology#persistent-field]] value formated to appropriate [[UI Type|Terminology#ui-type]]
onChange | function | mandatory | - | Handler called when component's value changes.<pre><code class="javascript">function(&lt;serializable, new field value&gt;) &#123;<br />&nbsp;&nbsp;...<br />&nbsp;&nbsp;return;  // return value is ignored<br />&#125;</code></pre>
onBlur | function | optional | - | Handler called when component loses focus.<pre><code class="javascript">function() &#123;<br />&nbsp;&nbsp;...<br />&nbsp;&nbsp;return;  // return value is ignored<br />&#125;</code></pre>

### Embedded FieldInputComponents

In CRUD Editor here are two embedded FieldInputComponents:

FieldInputComponent | id
---|---
[BUILTIN_INPUT](#builtin_input) | "input"
[BUILTIN_RANGE_INPUT](#builtin_range_input) | "rangeInput"

For being treated as embedded, string id must be used.  Additionally, the embedded FieldInputComponents can be imported from CRUD Editor package:

```javascript
import { BUILTIN_INPUT, BUILTIN_RANGE_INPUT } from '@opuscapita/react-crudeditor';
```

Embedded FieldInputComponents also accept all props defined for [FieldInputComponent](#fieldinputcomponent).

#### BUILTIN_INPUT

Singular input field.

props.type | Description | UI Type | Auto-convertable field types
---|---|---|---
`string` | Regular input field which works with strings | UI_TYPE_STRING | FIELD_TYPE_STRING, FIELD_TYPE_BOOLEAN, FIELD_TYPE_DECIMAL, FIELD_TYPE_INTEGER, FIELD_TYPE_STRING_DATE, FIELD_TYPE_STRING_DECIMAL, FIELD_TYPE_STRING_INTEGER
`checkbox` | Checkbox | UI_TYPE_BOOLEAN | FIELD_TYPE_BOOLEAN
`date` | [DateInput](https://opuscapita.github.io/react-dates//branches/master/index.html?currentComponentName=DateInput) | UI_TYPE_DATE | FIELD_TYPE_STRING_DATE
`integer` | Input which accepts only numbers and `-` sign and formats using [i18n](https://github.com/OpusCapita/i18n).formatNumber | UI_TYPE_INTEGER | FIELD_TYPE_STRING_INTEGER, FIELD_TYPE_INTEGER, FIELD_TYPE_BOOLEAN, FIELD_TYPE_STRING
`decimal` | Input which accepts only numbers and `-` sign and formats using [i18n](https://github.com/OpusCapita/i18n).formatDecimalNumber | UI_TYPE_DECIMAL | FIELD_TYPE_STRING_DECIMAL, FIELD_TYPE_DECIMAL, FIELD_TYPE_BOOLEAN, FIELD_TYPE_STRING

#### BUILTIN_RANGE_INPUT

Range input field.

props.type | Description | UI Type | Auto-convertable field types
---|---|---|---
`string` | Range input which works with strings | UI_TYPE_STRING_RANGE_OBJECT | FIELD_TYPE_DECIMAL_RANGE, FIELD_TYPE_INTEGER_RANGE, FIELD_TYPE_STRING_DATE_RANGE, FIELD_TYPE_STRING_DECIMAL_RANGE, FIELD_TYPE_STRING_INTEGER_RANGE
`date` | [DateRangeInput](https://opuscapita.github.io/react-dates//branches/master/index.html?currentComponentName=DateRangeInput) | UI_TYPE_DATE_RANGE_OBJECT | FIELD_TYPE_STRING_DATE_RANGE
`integer` | Range input which accepts only numbers and `-` sign and formats using [i18n](https://github.com/OpusCapita/i18n).formatNumber | UI_TYPE_INTEGER_RANGE_OBJECT | FIELD_TYPE_STRING_INTEGER_RANGE, FIELD_TYPE_INTEGER_RANGE
`decimal` | Range input which accepts only numbers and `-` sign and formats using [i18n](https://github.com/OpusCapita/i18n).formatDecimalNumber | UI_TYPE_DECIMAL_RANGE_OBJECT | FIELD_TYPE_STRING_DECIMAL_RANGE, FIELD_TYPE_DECIMAL_RANGE

### Default FieldInputComponents

If you define just a [Field Type](#field-type) in Model Definition's **model.fields.\<field name\>.type** (and omit any custom render in **searchableFields** and **formLayout**), the following components will be default for the fields:

#### Common mappings for all Views

Field Type | Component | props.type
---|---|---
FIELD_TYPE_BOOLEAN | [BUILTIN_INPUT](#builtin_input) | 'checkbox'
FIELD_TYPE_STRING   | [BUILTIN_INPUT](#builtin_input) | 'string'
FIELD_TYPE_DECIMAL_RANGE  | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'decimal'
FIELD_TYPE_INTEGER_RANGE  | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'integer'
FIELD_TYPE_STRING_DATE_RANGE  | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'date'
FIELD_TYPE_STRING_DECIMAL_RANGE | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'string'
FIELD_TYPE_STRING_INTEGER_RANGE | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'string'

#### Mappings specific to Create/Edit/Show View

Field Type | Component | props.type
---|---|---
FIELD_TYPE_DECIMAL | [BUILTIN_INPUT](#builtin_input) | 'decimal'
FIELD_TYPE_INTEGER  | [BUILTIN_INPUT](#builtin_input) | 'integer'
FIELD_TYPE_STRING_DATE  | [BUILTIN_INPUT](#builtin_input) | 'date'
FIELD_TYPE_STRING_DECIMAL | [BUILTIN_INPUT](#builtin_input) | 'string'
FIELD_TYPE_STRING_INTEGER | [BUILTIN_INPUT](#builtin_input) | 'string'

#### Mappings specific to Search View (searchable fields)

Field Type | Component | props.type
---|---|---
FIELD_TYPE_DECIMAL | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'decimal'
FIELD_TYPE_INTEGER  | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'integer'
FIELD_TYPE_STRING_DATE  | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'date'
FIELD_TYPE_STRING_DECIMAL | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'string'
FIELD_TYPE_STRING_INTEGER | [BUILTIN_RANGE_INPUT](#builtin_range_input) | 'string'

### FieldRenderComponent

Custom React component for rendering [[Formated Instance|Terminology#instance]]'s [persistent](#persistent-field)/[composite](#composite-field) field value in Search Result listing.

Props:

Name | Type | Necessity | Default | Description
---|---|---|---|---
name | string | mandatory | - | Field name from Model Definition's **ui.search().resultFields**
instance | object | mandatory | - | Entity instance

### TabFormComponent

React component for a custom rendering of Tab form in create/edit/show Views.

Props:

Name | Type | Necessity | Default | Description
---|---|---|---|---
viewName | string | mandatory | - | [[View Name|Editor component#viewname]]
instance | object | mandatory | - | persistent instance
[doTransition](#dotransition) | function | optional | - | [Editor State](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#editor-state) change handler

### ViewComponent

React component for a custom View.

Props:

Name | Type | Necessity | Default | Description
---|---|---|---|---
viewState | object | mandatory | - | Custom [[View State|Editor component#viewstate]]
[doTransition](#dotransition) | function | optional | - | [Editor State](https://github.com/OpusCapita/react-crudeditor/wiki/Terminology#editor-state) change handler

### doTransition

This handler is called when

 - active View changes its [[State|Editor component#viewstate]], *name* argument is optional in such case;
 - another [[View|Editor component#viewname]] must be displayed, *state* argument is optional in such case.

```javascript
function ({
  ?name: <string, View Name>,
  ?state: <object, View State>
}) {
  ...
  return;  // return value is ignored.
}
```

Arguments:

Name | Default | Description
---|---|---
name | active View Name | To-be-displayed [[View Name|Editor component#viewname]]
state | `{}` | Full/sliced to-be-displayed [[View State|Editor component#viewstate]]

If View State is sliced, not given or `{}`, all not-mentioned properties retain their current values (or default values in case of initial View rendering).

### i18n Translations

Model Definition's **model.translations** object has translations for labels/messages defined in the model. Its shape should correspond to preferred format for [@opuscapita/i18n](https://github.com/OpusCapita/i18n) library.

Translation keys convention:

Translation Target | Translation Key | Default translation
---|---|---
Model name (shown in the header) | `"model.name"` | `"model.name"`
Model tab label | `"model.tab.<tab name>.label"` | `titleCase("<tab name>")`
Model section label | `"model.section.<section name>.label"` | `titleCase("<section name>")`
Model field label | `"model.field.<field name>.label"` | `titleCase("<field name>")`
Model field hint | `"model.field.<field name>.hint"` | -
Model field tooltip | `"model.field.<field name>.tooltip"` | -
Custom [Field Validation Error](#parsing-error-and-fieldinstance-validation-error) | `"model.field.<field name>.error.<error id>"` | `error.message \|\| error.id`
[Instance Validation Error](#parsing-error-and-fieldinstance-validation-error) | `"model.error.<error id>"` | `error.message \|\| <built-in error message>`

**titleCase()** converts its arugment from camelcase to titlecase, ex. `titleCase("maxOrderValue") === "Max Order Value"`.

[React context](https://reactjs.org/docs/context.html) *must* have `i18n` property with [I18nManager](https://github.com/OpusCapita/i18n) as its value.