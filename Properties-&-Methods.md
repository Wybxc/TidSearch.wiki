The `TidSearch` class contains the following properties or methods.
## search (function: String-> Promise <Array [Object]>)
Start a search. This method accepts the only parameter, the searched text.

When the `input` configuration item is specified, this method will be automatically called when the content of `input` changes (`input` event or `paste` event).

The `search` method returns a `Promise`, which represents the search result (an array of page elements in JSON).

## loaded (Promise)
A `Promise` object will be resolved when `TidSearch` is loaded.

You can execute some code after the initialization is complete as follows.
```javascript
const sch = new TidSearch ({/* Your Options... */});
sch.loaded.then(() => {
     // The code here will be executed after loading
});
```