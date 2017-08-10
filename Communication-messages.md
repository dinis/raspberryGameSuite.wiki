All possible communications messages exchanged between server and clients.

## Super messages

### GenericMessage
> It is an **interface** with two enums and a method to implement. This one is the mother of all message. Any message has to implement it.

### AuthenticatedMessage
> It is a **class** that implement the GenericMessage and it's only used to envelop the message with the information.  This envelop informs if it's enclosed message has authenticed permissions or not. It also transports a token to validate authentication and uses the message's direction.