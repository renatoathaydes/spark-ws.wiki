## Getting started

Add a dependency to Spark-WS:

```xml
<dependency>
    <group>com.athaydes.spark-ws</group>
    <artifact>spark-ws</artifact>
    <version>0.1</version>
</dependency>
```

Start coding:

```java
import static com.athaydes.sparkws.SparkWS.wsEndpoint;

public class HelloSparkWS {
    public static void main(String[] args) {
        wsEndpoint( "hello", ( session, message ) ->
            session.getBasicRemote().sendText( "Hello " + message ) );
    }
}
```

Run it using [this web page](http://www.websocket.org/echo.html).
Set `Location` to `ws://localhost:8025/hello`.

With Spark-WS, it's just as easy to use websockets as using REST with [SparkJava](http://sparkjava.com).

## Stopping the server

Call `stopServer()` to stop the server and clear all endpoints and configuration.

The server may be started again after being stopped by simply creating new endpoints.

## Creating endpoints

There are several different methods to create an endpoint:

1. provide an `onMessage` handler.

  ```java
  wsEndpoint( "path", ( session, message ) -> { /* handle message received */ } );
  ```

1. provide both  `onOpen` and `onMessage` handlers.

  ```java
  wsEndpoint( "path",
      ( session, config ) -> { /* handle connection opened */ },
      ( session, message ) -> { /* handle message received */ } );
  ```

1. provide `onOpen`, `onMessage` and `onError` handlers.

  ```java
  wsEndpoint( "path",
      ( session, config ) -> { /* handle connection opened */ },
      ( session, message ) -> { /* handle message received */ },
      ( session, error ) -> { /* handle error */ } );
  ```

1. provide `onOpen`, `onMessage`, `onError` and `onClose` handlers.

  ```java
  wsEndpoint( "path",
      ( session, config ) -> { /* handle connection opened */ },
      ( session, message ) -> { /* handle message received */ },
      ( session, error ) -> { /* handle error */ },
      ( session, closeReason ) -> { /* handle close connection */ } );
  ```

1. provide an `onMessage` handler and an implementation of `javax.websocket.Endpoint`.

  ```java
  wsEndpoint( "path",
          ( session, message ) -> { /* handle message received */ },
          new Endpoint() {
              @Override
              public void onOpen( Session session, EndpointConfig config ) {
                  // handle connection opened
              }

              @Override
              public void onClose( Session session, CloseReason closeReason ) {
                  // optionally handle connection closed
              }

              @Override
              public void onError( Session session, Throwable error ) {
                  // optionally handle error
              }
          } );
  ```

## Broadcasting

When using websockets, it is often useful to broadcast a message to all clients connected to the same endpoint. To achieve this efficiently, Spark-WS provides a `broadcast` method:

```java
wsEndpoint( "chat",
    ( session, message ) -> broadcast( session, message ) );
```

Or, equivalently (but cooler):


```java
wsEndpoint( "chat", SparkWS::broadcast );
```
