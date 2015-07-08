How to establish WebSocket connection using Book Service sample:

First, ensure there are `ServerContainerInitializeListener` and `WSConnectionTracker` listeners declared in web.xml

When the application is deployed, try any WebSocket client (for example Advanced REST Client) and connect to `ws://localhost:8080/book-service/ws`.

Now, when connection has been succesfully established, it is possible to send and receive messages through WebSocket. For example, send following message:

`{"method":"GET","path":"/books", "uuid":"1"}`

'{"method":"GET","path":"/books","responseCode":202,"uuid":"1"}
{"headers":[{"name":"Content-Type","value":"application/json"}],"method":"GET","path":"/books","responseCode":200,"uuid":"1","body":"[{\"price\":19.37,\"title\":\"JUnit in Action\",\"pages\":386,\"author\":\"Vincent Massol\",\"id\":\"101\"}]"}'