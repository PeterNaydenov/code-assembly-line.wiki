 Describes process of drawing current data with template.

## Fields
```js
  { 
       do: 'draw'
     , template: templateName
     , as: newParam
     , missData?: missFullDataStrategy
     , missField?: missFieldStrategy
     , hook?: hookFunction
  }
```

## Types
* **templateName**: string.
* **newParam**: string. Keep existing current data. Put drawing results in newParam property.
* **missFullDataStrategy**: '_hide' | '_fn' | string. Behaviour of render-engine if not full dataset available. Could hide the block or substitute with custom error. '_fn' will search for hook function. Missing 'missData' will render block with template placeholders.
* **missFieldStrategy**: '_hide' | '_position' | '_fn' | string. Behaviour of render-engine on missing data-field. Placeholder could be hidden, substituted with placeholder name or customized with error message. '_fn' will execute hook function. Missing 'missField' property will render blocks with template placeholders.
* **hookFunction** : string. Hook function that will be executed if missFieldStrategy or missFullDataStrategy are set to '_fn'.

**NOTE**: There is no practical reason to use 'missData' and 'missField' together. Use just one of them.

## Example:
```js
// Draw data with template 'li'. Hide the rendered block if some placeholder is neglected.   
{ do: 'draw', template: 'li', missData: '_hide' }

```
   