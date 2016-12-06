Source: [https://www.codeproject.com/articles/866547/publisher-subscriber-pattern-with-event-delegate-a](https://www.codeproject.com/articles/866547/publisher-subscriber-pattern-with-event-delegate-a)

Publisher/Subscriber pattern is one of the variations of the Observer designer pattern introduced by GOF in software development. In Publisher/Subscriber pattern publisher (entry responsible for publishing message) publish message and there are one or more Subscriber (entity who subscribe (i.e. interested in message) to particular message type)  who capture published message. 

As in below image, Mobile operator publisher(broadcast) message (Message of Cricket Score and Message of Latest News) and message capture by the customer cells who subscribed for the message(Customer1 & Customer2 capture cricket score message and Customer3 & Customer4 capture latest news message).

![](https://raw.githubusercontent.com/mariadinh/Education/master/CSharp_PubSub_Pattern/message_of_subscriber.png)

I have learned two ways to achieve this pattern from the source article: **Event/Delegate** and **EventAggregator**