All possible communications messages exchanged between server and clients.

## Super messages

### GenericMessage
> It is an **interface** with two enums and a method to implement. This one is the mother of all message. Any message has to implement it.

* Structure
  * **enum** Direction
  > restrict the message's direction to **CLIENT_TO_SERVER** and **SERVER_TO_CLIENT**
  * **enum** AnswerType
  > restrict the possible answers to **SUCCESS** and **ERROR**
  * **Direction** GetDirection();
  >  Method to override to define if the message is from server or from client, using the **enum** Direction.