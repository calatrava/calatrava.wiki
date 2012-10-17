# Pages

Pages are the corner-stone of the cross-platform UI of Calatrava
apps. The kernel of your app uses page references which Calatrava
bridges to the native page implementations you provide. When
implementing a Calatrava app you need to use the interface provided
by a page reference in your cross-platform logic, and also implement
the native pages according to the Calatrava pattern.

## Page References

To get a page reference call `calatrava.bridge.pages.pageNamed()`,
passing in the name of the page as a string. The page name will be a
single word, camel-cased. The object returned provides a simple
interface.

* `get(&lt;fieldName&gt;, &lt;callback&gt;)`: Reads a value from a
  field on the page, and then passes that value to the provided
  callback function. *Requires a native implementation.*

* `getMany(&lt;fieldNameArray&gt;, &lt;callback&gt;)`: Reads the
  values from each of the fields named in the array and then passes a
  single hash with all those values to the callback. The keys to the
  hash will be the names of the fields.

* `render(&lt;viewMessage&gt;)`: Updates the UI of the page to match
  the data in the passed `viewMessage` object. This is like a view
  model, but instead of a simple hash of data, it will typically
  contain top-level keys that affect which parts of the page are to be
  re-drawn. The native implementation of `render` is the most complex
  part of any page. *Requires a native implementation.*
  
* `bind(&lt;event&gt;, &lt;callback&gt;)`: Attaches a callback to a
  single event. The event is just a string. As events are bound at the
  page level, these will not be events like 'click' and will instead
  be more semantic, like 'search'.
 
* `bindAll(&lt;bindings&gt;)`: Attaches many callbacks to events. Each
  key is the name of the event, and the value at that key is the
  callback for the event.

Only the `get` and `render` functions correspond to functions that you
have to implement for your native pages. However, these aren't the
only functions you need to implement.

## Mobile Web & Shell Page Implementations

## iOS Page Implementations

## Android Page Implementations
