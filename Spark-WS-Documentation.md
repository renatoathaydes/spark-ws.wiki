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
