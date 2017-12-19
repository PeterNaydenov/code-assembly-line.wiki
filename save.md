Save current data as ... There are three options: template, data, process 

- template: Mostly used for multistep rendering;
- process: Provide process as render of template + missing data;
- data: Creates data that is ready to use from other processes;



Process save also checks for:

- Current-data is in proper format. All savings are in current-data is a string. All templates are strings;
- If template name already exists and configuration settings for overwriting them;

## Fields
```js
 { 
      do   : 'save'
    , as   : place
    , name : itemName 
 }
```



## Types
 
* **place**: enum { 'template', 'process', 'data', 'block' }
* **itemName**: string.



## Example
```js
  { do: 'save', as: 'template', name: 'theme1/login' }

```

Will create new template 'theme1/login' and will put there the information from current-data.