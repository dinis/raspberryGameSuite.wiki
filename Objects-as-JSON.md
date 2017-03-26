# Motivation

## The current situation

The client application and the server application communicate using java objects.

### The messages

There are few different messages, all of them implementing an Interface **GenericMessage**

```java
package pt.dinis.common.messages;
import java.io.Serializable;

public interface GenericMessage extends Serializable {
    enum Direction {SERVER_TO_CLIENT, CLIENT_TO_SERVER}
    Direction getDirection();
}
```

For each type of message there is an abstract class, implementing GenericMessage, for example, for all user related messages there is an **UserMessage**:

```java
package pt.dinis.common.messages.user;
import pt.dinis.common.messages.GenericMessage;

public abstract class UserMessage implements GenericMessage {
    public enum AnswerType{SUCCESS, ERROR}
}
```
For each kind of message there is an implementation, for example a **LoginRequest** is a message sent by the client to the server asking for login:

```java
package pt.dinis.common.messages.user;

public class LoginRequest extends UserMessage {
    private String name;
    private String password;

    public LoginRequest(String name, String password) {
        if (name == null) throw new IllegalArgumentException("Name cannot be null");
        this.name = name;
        if (password == null) throw new IllegalArgumentException("Password cannot be null");
        this.password = password;
    }

    public String getName() {
        return name;
    }

    public String getPassword() {
        return password;
    }

    @Override
    public Direction getDirection() {
        return Direction.CLIENT_TO_SERVER;
    }
}
```

There is a special message that encapsulates another message and adds a token, this is called an **AuthenticatedMessage**:

```java
package pt.dinis.common.messages;

public class AuthenticatedMessage implements GenericMessage {

     private GenericMessage message;
     private String token;

     public AuthenticatedMessage(GenericMessage message, String token) {
          if (message == null) throw new IllegalArgumentException("GenericMessage cannot be null");
          this.message = message;
          this.token = token;
     }

     public GenericMessage getMessage() {
          return message;
     }

     public String getToken() {
          return token;
     }

     public boolean isAuthenticated() {
          return (token != null);
     }

     @Override
     public Direction getDirection() {
          return message.getDirection();
     }
}
```

### Sending a message 

In order to send a message through a TCP/IP socket we do the following:

```java
private static ObjectOutputStream out; 
out = new ObjectOutputStream(socket.getOutputStream());
GenericMessage message = new LoginRequest("UserName", "Password");
out.writeObject(message);
```

### Receiving a message

If we want to receive a message, we just need to read the input, of course there could be some exceptions that we are not writing here.

```java
private static ObjectInputStream in;
in = new ObjectInputStream(socket.getInputStream());
GenericMessage message = (GenericMessage) in.readObject();
```