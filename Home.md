Welcome to the "Server Sent Event - Test Automation"
===

## Overview
This is a multi module gradle project which has below 3 modules. Explained detail in further sections

- sse-client, 
- sse-server and 
- sse-test-automation

## In action

![hello_gif](https://1.bp.blogspot.com/-y7matVxd_Nk/XGCPsfZhmII/AAAAAAAAAQo/5kMXIQgrZ4AZu0jB7MlFexRYvAS6W9V-QCLcBGAs/s400/running%2Bdemo.gif)

### project "sse-client"

Establish a SSE connection to REST endpoint exposed by sse-server project.
This is achieved with `EventSource` java object with the help of an open source lib [okhttp-eventsource](https://github.com/launchdarkly/okhttp-eventsource#okhttp-eventsource)

This project has `ClientEventHandler` which overrides a `onMessage` method. When server push an event, onMessage method gets invoked and you can retrieve message here.

### project "sse-server"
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
### project "sse-test-automation"

This module automates three activities together

* a) client subscription for SSE connection,
* b) triggering message on the server, and 
* c) asserting if the client has received the published events.

sse-test-automation project is the key of part of this repository, because that's the whole purpose of creating this repository to talk about SSE automation testing.

## SSE Tests - How it Works Manually

In your application code, you will have client code which will make use of browser supported EventSource object to establish SSE connection with server. 

To test it, you will normally open browser, making a connection to SSE channel and then wait for the push notification to receive on the browser when an event is triggered on the server.

To test with multiple clients, you might open multiple browsers and do the same tests.

Challenges with this manual tests of SSE are:- 
- can you automate this test behaviour? :confounded:
- can you assert that message received by the client is correct? :flushed:
- can you run this test steps with any build tools?  🏃 
- could be more .... 

```javascript

var source = new EventSource('<REST API URL>');

```

## SSE Tests - Automation

This project does the following:
- Simulate your client ( UI/js or html ) behaviour with Java based libraries which then establish SSE connection to server.
    
    **Step 1:-**  Java client library of EventSource object to establish SSE connection.

```java
   public Map<String, String> subscribeClient(String uuid) throws InterruptedException {

        EventHandler eventHandler = new ClientEventHandler();
        String url = String.format("http://localhost:8080/subscribe");
        EventSource.Builder builder = new EventSource.Builder(eventHandler, URI.create(url));
        System.out.println("client establishing connection");
        try (EventSource eventSource = builder.build()) {
            eventSource.setReconnectionTimeMs(3000);
            eventSource.start();

            TimeUnit.SECONDS.sleep(5);
        }

        System.out.println("execution success");
        return new HashMap() {{put("status", "success");}};
    }

```

    **Step 2:-**  ZeroCode framework capability to directly call a java method from json declarative type

```json

{
   "scenarioName": "client 1 making connection",
   "steps": [
       {
         "name": "subscribe_client_1",
         "url": "com.xp.sseclient.SseClient",
         "operation": "subscribeClient",
         "request": "",
         "assertions": {
         }
      }

   ]
}

```

- Triggers an event on the server.

  Refer [event_publish.json](https://github.com/BeTheCodeWithYou/Spring-Boot-SSE/blob/master/sse-test-automation/src/test/resources/event_publish.json)

- Assert if the client ( java based library with SSE connection ) has received message or not.

In the same file [event_publish.json](https://github.com/BeTheCodeWithYou/Spring-Boot-SSE/blob/master/sse-test-automation/src/test/resources/event_publish.json) with below steps

```javascript
     {
         "name": "sleep",
         "url": "com.xp.util.Delay",
         "operation": "delay",
         "request": 5,
         "assertions": {}
      },
      {
         "name": "asserting_client_received_event",
         "url": "com.xp.sseclient.ClientEventHandler",
         "operation": "validateAssertion",
         "request": "",
         "assertions": 2
      }

```

For simplicity, I have just added sse-client project code into sse-test-automation project, but you can always define dependencies of sse-client into sse-test-automation project as well.

[ZeroCode TDD Framework](https://github.com/authorjapps) dependency is added to achieve this automation tests.

EventSource Java library, [okhttp-eventsource](https://github.com/launchdarkly/okhttp-eventsource#okhttp-eventsource) is used as dependency
```gradle
compile group: 'junit', name: 'junit', version:'4.12'
compile group: 'org.jsmart', name: 'zerocode-rest-bdd', version:'1.2.11'
compile group: 'com.launchdarkly', name: 'okhttp-eventsource', version: '1.9.0'
```




