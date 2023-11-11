[[Home]]

## Contents
1. [Arrays js](array-js)
2. [Data streaming](#data-streaming)
3. 

----
_My notes for the future_
```
Collections of useful snipped used in some moment and kept as know-how...
```

----
#### #array-js
##### Merge arrays
```js
var array1 = ['Monday'];
var array2 = ['Tuesday', 'Wednesday'];

// merge array1 and array2 (IMMUTABLE)
const mergeResult = [...array1, ...array2];

// merge array1 and array2 (IMMUTABLE)
const mergeResult = array1.concat(array2);
const mergeResult = [].concat(...array1, ...array2)

// merge array2 into array1 (MUTABLE)
array1.push('Tuesday');
array1.push(...['Wendnesday', 'Thursday']);

// merge array2 into array1 (MUTABLE)?
Array.prototype.push.apply(array1, array2)

```

#### #data-streaming  

links:
https://dev.to/techfortified/realtime-data-streaming-using-server-sent-eventssse-with-reactjs-and-nodejs-2aak
https://www.jsdiaries.com/dynamic-website-design-with-event-source/
https://auth0.com/blog/developing-real-time-web-applications-with-server-sent-events/
https://web.dev/eventsource-basics/
// **WebSockets**
```js

```

// **Server-Sent Events**
```java

```

----