Welcome to the Spring-Boot-SSE Test Automation 
===

## Overview
This is a multi module gradle project which has below 3 modules. Explained detail in further sections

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

This project is the key of part of this repository, because that's the whole purpose of creating this repository to talk about SSE automation testing.

## SSE Tests - How it Works Manually

In your application code, you will have client code which will make use of browser supported EventSource object to establish SSE connection with server. 

To test it, you will normally open browser, making a connection to SSE channel and then wait for the push notification to receive on the browser when an event is triggered on the server.

To test with multiple clients, you might open multiple browsers and do the same tests.

Challenges with this manual tests of SSE are:- 
- can you automate this test behaviour?
- can you assert that message received by the client is correct?
- can you integrate this test steps with any build tools?
- could be more ....

```javascript

var source = new EventSource('<REST API URL>');

```

## SSE Tests - Automation

This project does the following:
- Simulate your client ( UI/js or html ) behaviour with Java based libraries which then establish SSE connection to server.
- Triggers an event on the server.
- Assert if the client ( java based library with SSE connection ) has received message or not.

For simplicity, I have just added sse-client project code into sse-test-automation project, but you can always define dependencies of sse-client into sse-test-automation project as well.

[ZeroCode TDD Framework](https://github.com/authorjapps) dependency is added to achieve this automation tests.

## Running SSE Automation Tests


## Conclusion