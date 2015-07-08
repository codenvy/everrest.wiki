How to establish WebSocket connection using Book Service sample:

First, ensure there are `ServerContainerInitializeListener` and `WSConnectionTracker` listeners declared in web.xml

When the application is deployed, try any WebSocket client (for example Advanced REST Client) and connect to `ws://localhost:8080/book-service/ws`:

![](https://raw.githubusercontent.com/wiki/codenvy/everrest/images/WebSocketConnect.png)

Now, when connection has been succesfully established, it is possible to send and receive messages through WebSocket. For example, send following message:

`{"method":"GET","path":"/books", "uuid":"1"}`

As result, you should see two response messages:

![](https://raw.githubusercontent.com/wiki/codenvy/everrest/images/WebSocketResponse.png)