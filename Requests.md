# Service Requests

A request is submitted to a channel by a message client, or initiated as part of a system event. The request message must be properly formatted or it will be rejected and routed to the Invalid Requests channel.

The client software module sends requests to the approriate channel for that type of message.

The server (a/k/a Message Broker or Message Controller) receives the request and routes it to the appropriate back-end service. The calls to appropriate content-based routers are documented in the metadata which describe how specific topics, plans, channels and messages work.

![](https://i.imgur.com/jGkLztu.jpg)


The back-end service processes are Python classes with names like `*_response.py`. They are also referred to, colletively, as the Messaging Gateway. See the [Service Message Responses](Responses) section for more information.

The back-end service processes the request, including setting the appropriate expiration time, writing the content to the `Harvest` [Namespace](Namespaces), and returning a key to the server component, which then sends it to the messaging channel. Clients pick up the response key and read the response content from the Response Message Store.

The current system relies entirely on message expirations. There is no delete flag created once a message is read from the Harvest namespace. This could change, but that is the current design, aimed at minimizing fragility and maximizing robustness.

