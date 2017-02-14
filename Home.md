The Holojam node module enables quick and easy integration with the Holojam protocol & network conventions in javascript for flexible and low-latency communication between clients.

## Setup

There always needs to be exactly one full Holojam server, which routes messages (updates, events) for the entire Holojam network. Direct messaging is technically possible, but unsupported and not advised.

Requiring `holojam-node` and passing in `['full']` as an argument to the constructor will automatically start a full server for you on the default IP address (0.0.0.0). Pass in an IP as the second argument if desired.

_e.g._

```js
const holojam = require('holojam-node')(['full'],'192.168.1.42');
```

Passing no parameters to the constructor will default to a full server with web support.

A network may contain (and often contains) multiple Holojam nodes, as long as there is not more than one full server. Emitter nodes send data upstream, but can't process incoming data:

```js
const holojam = require('holojam-node')(['emitter'],'192.168.1.42');
```
_Note: the IP specified in this case refers to the address of the (target) full server, presumably running somewhere else._

Sink nodes only receive data from the server (downstream):

```js
const holojam = require('holojam-node')(['sink']);
```
_Note: specifying an IP here is irrelevant as packets are received via multicast._

## Protocol

Packets are routed through the Holojam network either as _updates_ or _events_. An update is essentially an array of "flakes"--generic Holojam objects.
An event only has one flake. A _notification_ is an abstraction over an event, which contains just a label (string).

Creating flakes in javascript is as simple as filling out (or not) their optional array parameters. See code examples below for dealing with flakes.

Once you have an array of flakes (or single flake, in the case of an event), pass it to `BuildUpdate(scope,flakes)`, `BuildEvent(scope,flake)`, or `BuildNotification(scope,label)`. The `scope` argument is a namespace for your data.

The build functions return an object which you can then pass in to `Send(nugget)` or `SendToWeb(nugget)`.

## Example

_emitter.js_
```js
const holojam = require('holojam-node')(['emitter']);

setInterval(() => {
   holojam.Send(holojam.BuildUpdate('example', [
      {
         label: 'my-flake-0',
         triples: [ //Two vector3s
            {x:0, y:1, z:2},
            {x:3, y:4, z:5}
         ],
         quads: [ //One vector4
            {x:6, y:7, z:8, w:9}
         ],
         floats: [10.11, 12.13], //Two floats
      },{
         label: 'my-flake-1',
         ints: [14], //One int
         chars: [-128, 127], //Two signed bytes
         text: 'some text' //A string
      }
   ]));
}, 16);

setInterval(() => {
   holojam.Send(holojam.BuildEvent('example', {
      label: 'my-event', text: 'some event data'
   }));
   holojam.Send(holojam.BuildNotification('example', 'my-notification'));
}, 1000);
```

_full.js_
```js
const holojam = require('holojam-node')();
```

_sink.js_
```js
const holojam = require('holojam-node')(['sink']);

holojam.on('update',(flakes,scope,origin) => {
   console.log(
      'Update received with ' + flakes.length
      + ' ' + (flakes.length==1? 'flake':'flakes') + ':'
   );
   flakes.forEach((flake) => {
      console.log('  ' + scope + '.' + flake.label);
   });
});

holojam.on('my-event',(flake,scope,origin) => {
   console.log('Received ' + scope + '.my-event from ' + origin + ':');
   console.log('  ' + flake.text);
});

holojam.on('my-notification',(flake,scope,origin) => {
   console.log('Received ' + scope + '.my-notification from ' + origin);
});
```