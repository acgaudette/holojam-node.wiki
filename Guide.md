The Holojam node module enables quick and easy integration with the Holojam protocol & network conventions in javascript for flexible and low-latency communication between clients.

## Setup

There always needs to be exactly one full Holojam server (the relay), which routes messages (updates, events) for the entire Holojam network. Direct messaging is technically possible, but unsupported and not advised.

Requiring `holojam-node` and passing in `['relay']` as an argument to the constructor will automatically start a full server for you on the default IP address (0.0.0.0). Pass in an IP as the second argument if desired.

_e.g._

```js
const holojam = require('holojam-node')(['relay'], '192.168.1.42');
```

Passing no parameters to the constructor will default to a full server with web support.

A network may contain (and often contains) multiple Holojam nodes, as long as there is not more than one relay. Emitter nodes send data upstream, but can't process incoming data:

```js
const holojam = require('holojam-node')(['emitter'], '192.168.1.42');
```
_Note: the IP specified in this case refers to the address of the (target) relay, presumably running somewhere else._

Sink nodes only receive data from the relay (downstream):

```js
const holojam = require('holojam-node')(['sink']);
```
_Note: specifying an IP here is irrelevant as packets are received via multicast._

"Client" nodes, i.e. combined emitter/sink nodes send data upstream and receive data downstream from the relay:

```js
const holojam = require('holojam-node')(['emitter', 'sink']);
```

## Protocol

Packets are routed through the Holojam network either as _updates_ or _events_. An update is essentially an array of "flakes"--generic Holojam objects.
An event only has one flake. A _notification_ is an abstraction over an event, which contains just a label (string).

Creating flakes in javascript is as simple as filling out (or not) their optional array parameters. See code examples below for dealing with flakes.

Once you have an array of flakes (or single flake, in the case of an event), pass it to `BuildUpdate(scope, flakes)`, `BuildEvent(scope, flake)`, or `BuildNotification(scope, label)`. The `scope` argument is a namespace for your data.

The build functions return an object which you can then pass in to `Send(nugget)` or `SendToWeb(nugget)`.

## Examples

See [here](https://github.com/acgaudette/holojam-node/tree/master/examples) for working code examples: `emitter.js`, `relay.js`, `client.js`, and `sink.js`. Run them on the same machine to send contrived data back and forth.