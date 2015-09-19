# Signum React

The future (or present?) of web development is _Single Page Applications_ and **React**, from Facebook, looks like the most promising alternative. 

What we like about SPA: 
* Fast and fluid UI
* Client code is more understandable, because you're sending (JSON) entities back and forth, not pieces of HTML. 

What we like about React: 

* It's small an unopinionated, reducing the surface of conflict with Signum Framework. 
* There are less things to learn because the templating engine is Javascript. It's also super-expressive since the updates are just re-draws.
* Using TypeScript 1.6 and JSX support even the view <-> model bindings are strongly typed, this is a killer feature that sets react apart from any other UI framework (Angular, Aurelia... WPF).
* Can be rendered in the server as well, important for SEO for public catalogs etc... 
 
React promotes a unidirectional model-to-view binding and then use old-school events to update the model and redraw the control. This is efficient because only the virtual DOM is re-drawn (fast) and then compared with the real DOM (slow) to apply the minimal changes possible. 

The default way in order to tell React when the view has changed is to use [`setState`](https://facebook.github.io/react/docs/component-api.html#setstate) and primitive types. This will work for many cases but not for binding big entity graphs. Fortunately `forceUpdate` is also available for this options.  

Moving to react is going to take some work. Any help will be appreciated. 

Here are the foreseen tasks:

### Framework:

* [x] Create entity proxies in Typescript using T4
   * [ ] Consider splitting files per namespace instead of assembly
* [ ] Serialize/deserialize entities in JSON using Json.Net
   * [ ] Mappings needed?

* [ ] Expose entities metadata to TypeScript (Types, Translations, UI Permissions)
  * [ ] Web.Api controllers
  * [ ] TypeScript classes
* [x] TypeContext and EntityComponent
  * [ ] Solution for ViewOverrides
* [ ] EntityLines
   * [ ] ValueLine
   * [ ] EntityLine
   * [ ] EntityCombo
   * [ ] EntityList
   * [ ] EntityStrip
   * [ ] EntityRepeater
   * [ ] EntityCheckBoxList

* [ ] Tabs

* [ ] Operations
   * [ ] Construct
   * [ ] ConstructFrom
   * [ ] ConstructFromMany
   * [ ] Exceute
   * [ ] Delete

* [ ] DynamicQueries
  * [ ] TypeScript definitions (FindOptions, ResultTable, QueryToken, etc...)
  * [ ] Create Web.Api controllers
  * [ ] QueryTokenBuilder
  * [ ] FilterBuilder
  * [ ] SearchControl
    *  [ ] Pagination
    *  [ ] Add/remove/rename columns
    *  [ ] Column/row styling
  * [ ] CountSearchControl

* [ ] Signum.Utilities in TS as we need it
  * [ ] LINQ stuff (groupBy, distinct, etc..)
  * [ ] translation, to ago string, etc...
  * [ ] string extensions

### Extensions:  
* [ ] Authorization
  * [ ] Login / Remember password / etc..
  * [ ] Admin rules
* [ ] Disconnected
* [ ] Isolation
* [ ] Charting
  * [ ] ChartRequest
  * [ ] UserChart
  * [ ] ChartScript
* [ ] UserQueries
* [ ] Dashboard
  * [ ] GridRepater
  * [ ] Dashboard edit
  * [ ] Dashboard view
* [ ] Omnibox
* [ ] Map
* [ ] Excel
* [ ] Cache
* [ ] Profiler
* [ ] Files
  * [ ] FileLine
* [ ] Processes
* [ ] Scheduler
* [ ] Word
* [ ] Mailing
* [ ] SM
* [ ] Notes
* [ ] Alerts
* [ ] Translations
  * [ ] Code Translations View / Sync
  * [ ] Entity Translation View / Sync
* [ ] Help
* [ ] Selenium React Test
  * [ ] Lines
  * [ ] Operations
  * [ ] SearchControl