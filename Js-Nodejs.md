[[Home]]

## JavaScript / Node.js Cheatsheet

## Contents
1. [Arrays](#array-js)
2. [Data streaming](#data-streaming)

----
_My notes for the future_
```
Collections of useful snippets used in real work and kept as quick know-how.
```

----
#### #array-js
##### Merge arrays

Use these when combining values such as `["John"]` with `["Jane", "Foo"]`. The first two options return a new array, while the others mutate the original one.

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

Useful references for SSE and browser push streams:
https://dev.to/techfortified/realtime-data-streaming-using-server-sent-eventssse-with-reactjs-and-nodejs-2aak
https://www.jsdiaries.com/dynamic-website-design-with-event-source/
https://auth0.com/blog/developing-real-time-web-applications-with-server-sent-events/
https://web.dev/eventsource-basics/

Use this section to compare browser communication patterns:

// **WebSockets**
```js

```

// **Server-Sent Events**
```java

```

Short rule of thumb:

- WebSockets are bi-directional and work well for chat, live dashboards, or collaborative editing.
- Server-Sent Events are one-way (server to browser) and are usually simpler for notifications or progress updates.

----
