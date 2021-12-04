## File Structure

> ### Classes
> - [`classes-data.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-data.js)
> <br/> A represention of our `Champion` and `Tag` objects. They are not used to create objects and their creation is handled by `classes-editors.js`
> <br/> They contain `load()` methods and `static` utility methods for their respective classes.
> 
> - [`classes-editors.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-editors.js)
> handles CRUD operations for `Champion` and `Tag` objects. <br/>
> [`classes-parsers.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes-parsers.js)
> contains methods to parse data from other sources. <br/>
> These are used within `edit.js` only.
> 
> - [`classes-list.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes.js)
> is used within `index.js` to handle `Champion` and `Tag` objects' lists. 
> 
> - [`classes.js`](https://github.com/bahtyr/champsdb/blob/main/js/classes.js)
> contains every other JS Class.
>
> ### Page Controllers
> - `edit.js` `index.js` <br/>