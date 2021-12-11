### Classes
- [`classes-data.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-data.js)
<br/> A represention of our `Champion` and `Tag` objects.
<br/> They are not used to create objects and their creation is handled by `classes-editors.js`.
<br/> They contain `load()` methods and `static` utility methods for their respective classes.

- [`classes-editors.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-editors.js)
handles CRUD operations for `Champion` and `Tag` objects. <br/>
[`classes-parsers.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-parsers.js)
contains methods to parse data from other sources. <br/>
These are used within `edit.js` only.

- [`classes-lists.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-lists.js)
is used within `index.js` to handle `Champion` and `Tag` objects' lists. 

- [`classes.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes.js)
contains every other JS Class.

### Page Controllers
- `index.js` `edit.js`<br/>


<br/>

### index.js
- Responsible for everything including 'search / filter' functions.
- `champs = ChampionListManager()`
  - Holds `Champions` data,
  - Responsible for managing visible / hidden champions.
- `champsPrinter = ElementPrinter()`
  - contains DOM elements.
  - `index.js` uses to print, sort items etc...
  - `ChampionListManager` uses to show / hide items.


<br/>

### Index Page Layout
```
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              #body-wrapper                                                 │
├────────────────────────┤                     #center-wrapper                      ├────────────────────────│
├────────────────────────┼───────────────────┤ #content-wrapper ├───────────────────┼────────────────────────│
│                        │                   │                  │                   │                        │
│                        │                   │                  │                   │                        │
│  .header               │ .header           │   .header        │                   │                        │
│  #header__sidebar-2    │ #header__sidebar  │   #header__main  │                   │                        │
│                        │                   │                  │                   │                        │
│  .sides-outer          │ .sides-inner      │                  │ .sides-inner      │  .sides-outer          │
│  .left                 │ .left             │   .center        │ .right            │  .right                │
│                        │ #sidebar          │                  │                   │                        │
│                        │                   │                  │                   │                        │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```
