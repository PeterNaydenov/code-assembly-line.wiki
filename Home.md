##### *WORK IN PROGRESS...*

## Not a standard template engine
This page will try to describe general concepts and terms used by Code-Assembly-Line. Let's start with five major elements: Templates, processes, process-data, engine-data and blocks.



### Templates
Small-sized text blocks that contain text and placeholders only. Templates are not tied to the data-model and do not have any logic. Real logicless templates! Templates are a simple Javascript object in which the key is the name of the template, and the value is the template itself. One JS object can contain a lot of templates and could be treated as a template library:
```js
 const library = {
                     "welcome"     : "Welcome {{user}}"
                   , "age-message" : "{{user}} is {{age}} years old."
                }
```
Library contains two templates. **Template 'welcome'** has one placeholder '**user**'. Placeholders are surrounded by double curly brackets. Template '**age-message**' has two placeholders: '**user**' and '**age**'.



## Engine Data
Data records are represented by javascript object. Exactly like templates:
```js
 const dataBank = {
                       'alt'  : 'This image has no description'
                     , 'name' : 'Anonymous' 
                  }
```
Data-record '**alt**' with content 'This image has no description' and data-record '**name**' with content 'Anonymous'. Data can be used for localization purposes or like general available information. Data-records are visible from all render processes. Data can be used also like a library with default values.



## Process Data
Process data could be anything. It's data that we provide on starting process.
```js
 tplEngine.run ( 'processName', processData )
```
Process data could be anything: string, array or object. If data is array every 

## Processes
All the magic happen here. Process is ordered list of process-steps. Steps could do data-object manipulations, drawing data with templates, create new templates, and more. Process name is like macro-instruction that will give you a power to make your project almost as you talk: '**Create header, horizontal navigation. Body should have slider and article. Finish page with standard footer.**'. What process steps can do for you:
* Manipulation of process-data. Change, remove or add properties to all or selected process-data items;
* Rename properties to fit with template - alter;
* Rename template placeholders during process to fit a big data properties - alterTemplate;
* Create new properties by render data in a template;
* Merge rendered process-data items;
* Convert string process-data items to object;
* Render blocks




## The Engine
Simple templates, powerful process-steps, engine and process data. Engine is the playground for them:
* Take a template, render available data and set result as a new template for later use;
* Hide missing process-data fields and save result as ready to use block;
* Render process-data, but hide records that have missing data-fields;
* Render missing data-fields with alternative content from the engine-data;
* Use hook functions to customize render process during its execution;
* System placeholder for '_count' process-data items;
* System placeholder '_attr' for automatic html tags calculation;

How
```js

const doNavigation = []
// TODO: full working example demo
```