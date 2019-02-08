Welcome to the Spring-Boot-SSE Test Automation 
===

## Overview
This is a multi module gradle project which has below 3 modules, 
- see-client, 
- sse-server and 
- sse-test-automation

#### sse-client

Establish a connection to REST endpoint with SSE Emitter. 
This is achieve using the java `EventSource` java object by using an open source lib < put a link >
This project has `ClientEventHandler` which overrides a `onMessage` method. When server triggers an event, this method is invoked.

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

This module automates client subscription for SSE connection, triggering message on the server, and asserting if the client has received the published events.

## SSE Tests - How it Works Manually


## SSE Tests - Automation


## Running SSE Automation Tests


## Conclusion