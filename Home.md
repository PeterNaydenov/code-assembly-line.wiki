##### *WORK IN PROGRESS...*

## It's not a standard template engine
Engine works with templates, data and processes. All items are described in JSON compatible format, in a way to exchange resources via standard AJAX calls. Templates are logicless and are fully decoupled from the data. Partial rendering nature of this engine will give you an opportunity to balance rendering between server and client and you will be able to separate localization, design and data rendering processes. Choose a strategy on missing property values and have fine control on data during rendering process by using hook functions. In brief - **Code-Assembly-Line**.

This page describes general concepts and terms used in **Code-Assembly-Line**. If you know how engine was build, you will know how to use it on the best way. Let's get started.



## Templates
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
Data-record '**alt**' with content `This image has no description` and data-record '**name**' with content `Anonymous`. Data can be used for localization purposes or like general available information. Data-records **are visible from all render processes**. Data can be used also like a library with default values.



## Process Data
Process data has no predefined data structure. It's the data provided on starting process.
```js
  // process can be started with method 'run'
 tplEngine.run ( 'processName', processData )

```
Process data could be anything: string, array or object.



## Processes
All the magic happen here. Process is ordered list of process-steps. Steps could do data-object manipulations, drawing data with templates, create new templates, and more. Process name is like macro-instruction that will give you a power to make your project almost as you talk: '**Create header, horizontal navigation. Body should have slider and article. Finish page with standard footer.**'. What process steps can do for you:
* Manipulation of process-data. Change, remove or add properties to all or selected process-data items;
* Rename properties to fit with template - alter;
* Rename template placeholders during process to fit a data properties - alterTemplate;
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

Let's bring everything together in single code snippet:
```js
const 
       CodeAssemblyLine = require ( 'code-assembly-line')
     , tplEngine = new CodeAssemblyLine()
     ;

// --- PREPARE RESOURCES
const templateLib = {
                         'a' : '<a href="{{href}}">{{text}}</a>'
                       , 'li': '<li{{~~_attr}}>{{text}}</li>'
                       , 'ul': '<ul>{{text}}</ul>'
                     };


// processes
const doNav = [
                     { do: 'alterTemplate', tpl: 'a', data: { 'href': 'link'}   }
                   , { do: 'draw', tpl: 'a', missData: '_hide' }
                   , { do: 'set', as: 'text' }
                   , { do: 'add', select:'first', data: { 'className': 'first'}  }
                   , { do: 'draw', tpl: 'li' }
                   , { do: 'block',  }
                   , { do: 'set', as: 'text' }
                   , { do: 'draw', tpl: 'ul' } 
              ];
const saveNav = [{do:'block', name: 'nav' }]



// --- LOAD RESOURCES
tplEngine
      .insertTemplate ( templateLib )
      .insertProcess ( doNav, 'nav' )      
      .insertProcess ( saveNav, 'saveNav')
      

// -- PROCESS-DATA FOR NAVIGATION
const myNavData = [
                        { text: 'Home', link: 'home.html' }
                      , { text: 'Services', link: 'services.html' }
                      , { text: 'About', link: 'about.html' }
                      , { text: 'Just text' } // Ignored - no link. Look 2 row of 'doNav' -> missData: '_hide'
                      , { text: 'Contact', link: 'contact.html' }
                 ];

// --- RENDER AND RETREAVE
tplEngine.run (['nav','saveNav'], myNavData )
tplEngine.getBlock ( 'nav' )
```

Try this code in Runkit: [Code-assembly-line. Full render example](https://runkit.com/dreamgfx/code-assembly-line-full.render-example).