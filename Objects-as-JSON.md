# Motivation

## The current situation

The client application and the server application communicate using java objects.

```java
private static ObjectOutputStream out; 
out = new ObjectOutputStream(socket.getOutputStream());
GenericMessage message = new GenericMessage();
out.writeObject(message);
```

```java
private static ObjectInputStream in;
in = new ObjectInputStream(socket.getInputStream());
GenericMessage message = (GenericMessage) in.readObject();
```



