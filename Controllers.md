# Service Controllers, Servers, Message Brokers

The Controller component directs traffic on a given Channel. This component is often referred to simply as a **Server**.
 It is implemented as a python class with a module name like "[servicens]\_server.py".

The controller component has two asyncio tasks:
 * The "server" task, which handles a stream reader and a stream writer. On a specified host and port, it waits for and gathers messages for a given channel, which is subscribed to by a set of peers. When a message is received, then it is passed along to the channel's subscribers.
 * The "main" task, which launches the server.


The controller components are also collectively referred to as **Message Brokers**, a designation that encompasses their relationship to or activity as "routers" (directing requests to the __appropriate__ back-end process) as well as "traffic cops" (receving and sending message packets in general).
 
Along with handling traffic on the channels they operate as or interact with modules who perform as Content-Based Routers, meaning they send requests to the appropriate back-end response handlers as needed. In more complex cases, the content-based router is a separate object from the base controller.

The reponse components return a key to the message broker, which is what gets posted as a reply on the channel. The client can then use the key to retrieve the message from the Harvest namespace.
