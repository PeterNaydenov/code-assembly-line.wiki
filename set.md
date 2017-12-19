Convert current-data from string to object.

## Fields
```js
    { 
        do: 'set', 
        as: 'propertyName'
    }

```



## Types
* **propertyName**: string. Set will substitute string value with object with single **propertyName** that will take the value.
   



## Example
```js
   { do: 'set', as: 'text' }

```

If current-data is:
```js
    [
          'one'
        , 'two'
        , 'three'
    ]
```

After **set** process-step current-data will look like this:
```js
   [
        { text: 'one'}
      , { text: 'two'}
      , { text: 'three'}
   ]
```

