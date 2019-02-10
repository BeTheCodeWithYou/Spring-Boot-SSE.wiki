Welcome to the Spring-Boot-SSE Test Automation 
===

## Overview
This is a multi module gradle project which has below 3 modules. 
- see-client, 
- sse-server and 
- sse-test-automation

#### sse-client

Establish a SSE connection to REST endpoint exposed by sse-server project.
This is achieved with `EventSource` java object with the help of an open source lib [okhttp-eventsource].(https://github.com/launchdarkly/okhttp-eventsource#okhttp-eventsource)

This project has `ClientEventHandler` which overrides a `onMessage` method. When server push an event, onMessage method gets invoked and you can retrieve message here.

#### sse-server
This project exposes two rest end points. 

`/subscribe` for allowing client to establish SSE connection.

```Java
    @GetMapping("/subscribe")
    public SseEmitter subscribeForEvents() {
     ...
    }

```

`/events` for triggering events on the server, which in turn publish events to subscribed clients.
```Java

@PostMapping("/events")
    public void pushNewEventsToClients(@RequestBody String eventData) throws IOException {
     ...
    }

```
#### sse-test-automation

This module automates three activities together

a) client subscription for SSE connection, 
b) triggering message on the server, and 
c) asserting if the client has received the published events.

This project is the key of part of this repository, because that's the whole purpose of sharing this learning of SSE automation testing.

## SSE Tests - How it Works Manually

In your application code, you will have client code which will make use of browser supported EventSource object to establish SSE connection with server

```javascript

var source = new EventSource('<REST API URL>');

```


## SSE Tests - Automation


## Running SSE Automation Tests


## Conclusion