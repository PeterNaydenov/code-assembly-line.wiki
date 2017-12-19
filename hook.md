 Hook can start client function on specific place of process execution. Hooks names are available by requesting ` tplEngine.getHooks ( processList ) ` where processList is an array of process names. Function will return object with all hookNames where hook names look like this: 'processName/hookname'.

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
    { do: 'hook', name: 'navItems' }

```
Define hook named 'navItems'. External function will be executed if hook-function with this name was provided on running the process.

```js
// TODO: Add more information and examples about calling 'run' with hooks, hooks function structure. 
// Runkit playground is also a good idea.
```