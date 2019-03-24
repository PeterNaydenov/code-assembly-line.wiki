Hook can start client function on specific place of process execution. 
Find available hook names by requesting ` tplEngine.getHooks ( processList ) ` where processList is an array of process names. Function will return object with all hookNames where hook names look like this: 'processName/hookname'.

## Fields
```js
 { 
      do: 'hook'
    , name: hookName 
 }  
```

## Types

* **hookName**: string


## Example

```js
const
       process = [  // define simple process with 'hook' step in it
                  { do: 'draw', tpl: 'simple' }
                , { do: 'hook', name: 'afterSimple' }
                , { do: 'block', name: 'result' }
              ]
     , simpleTemplate = 'Just simple text, {{name}}!'
     ;

function simpleHook (current ) {
     // current is the result of process till current moment. Return next 'current' as result of hook function.
    return current.push ( 'Extension from the hook.' )
  } // simpleHook

const tplEngine = new CodeAssemblyLine();
tplEngine.insertProcess ( process, 'hookProcess' )
tplEngine.insertTemplate ({simple:simpleTemplate})

tplEngine.run ( 'hookProcess', { name: 'Johny' }, {afterSimple:simpleHook})  // provide hooks on running process
const result = tpl.getBlock ( 'result' )

// result > Just simple text, Johny! Extension from the hook
// TODO: Runkit playground
```