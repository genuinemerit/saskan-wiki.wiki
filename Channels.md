# Service Channels

A Channel is associated with a specific Host and one or more Ports.

![](https://i.imgur.com/JDcAR2M.jpg)

One or more topics or sub-topic are handled on a channel, meaning that the message broker (server) for those topics connects to a specific channel (or collection of channels) looking for messages relevant to the topics that it manages.

A channel's topic is subscribed to by a set of peers (clients). The __methods__ by which requests, subscriptions, and broadcast-style replies are handled are categorized as types of [Brokers](Brokers). 

