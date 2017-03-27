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

## The issue

Imagine that we want to write the server in a different language, we cannot send/receive java objects easily.
One possible solution should be write this messages into text, such that we can read in a different language.
After trying protobuf and having some difficulties we study here the idea of automatically transforming all messages into  JSON.

When we say automatically means that, we have to methods **ObjectToJson** and **JsonToObject** such that: 

1. We build a LoginRequest object
2. Using ObjectToJson, we transform the LoginRequest message to a JSON message
3. We send the message as text
4. Using JsonToObject, we transform the message back to a LoginRequest object
5. We interpret the message as usual

That way, later we can use a different client that can read Json files and communicate with server.
Perhaps will be ugly, but at least possible.

# The solution

## The tool

We use **jackson**. And we should add it *graddle* (or *maven*), adding to dependencies 

```java
compile group: 'com.fasterxml.jackson.core', name: 'jackson-databind', version: '2.8.7'
```

## How to change from JSON and Object

We need two static methods, one to decode from Json to GenericMessage and one do encode from GenericMessage to Json.
The **MessageUtil** class looks like:

```java
package pt.dinis.common.messages;

import com.fasterxml.jackson.annotation.JsonAutoDetect;
import com.fasterxml.jackson.annotation.PropertyAccessor;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import java.io.IOException;

public class MessagesUtils {
    private static ObjectMapper mapper;

    static private ObjectMapper getJSONMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.NONE);
        mapper.setVisibility(PropertyAccessor.FIELD, JsonAutoDetect.Visibility.ANY);
        mapper.configure(SerializationFeature.FAIL_ON_EMPTY_BEANS, false);
        mapper.enableDefaultTyping();

        return mapper;
    }

    static private ObjectMapper getMapper() {
        if (mapper == null) {
            mapper = getJSONMapper();
        }
        return mapper;
    }

    static public String encode(GenericMessage message) throws JsonProcessingException {
        mapper = getMapper();
        return mapper.writeValueAsString(message);
    }

    static public GenericMessage decode(String json) throws IOException {
        mapper = getMapper();
        return mapper.readValue(json, GenericMessage.class);
    }
}
``` 

The first time we call a *encode* or *decode* method, it gets an ObjectMapper and saves it in a variable mapper.

## Sending a message

In order to send a message we need to transform it before send, as shown here:

```java
private static PrintWriter out;
out = new PrintWriter(socket.getOutputStream(), true);
out.println(MessagesUtils.encode(message));
```

## Receiving a message

While receiving we need to transform it back to an object:

```java
private static BufferedReader in;
in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
GenericMessage message = MessagesUtils.decode(in.readLine());
```

## Messages

In order this to work, all messages should be changed. In fact the **GenericMessage** should become:

```java
package pt.dinis.common.messages;
import com.fasterxml.jackson.annotation.JsonTypeInfo;
import com.fasterxml.jackson.databind.annotation.JsonTypeIdResolver;
import java.io.Serializable;

@JsonTypeInfo(use = JsonTypeInfo.Id.CUSTOM, include = JsonTypeInfo.As.WRAPPER_OBJECT)
@JsonTypeIdResolver(MessagesIdResolver.class)
public interface GenericMessage extends Serializable {
    enum Direction {SERVER_TO_CLIENT, CLIENT_TO_SERVER}
    Direction getDirection();
}
```

Without any annotations, the JSON would be created without any indication what is the java class:

```json
{
  "name":"name",
  "password":"pass"
}
```

With
```java
@JsonTypeInfo(use = JsonTypeInfo.Id.CLASS, include = JsonTypeInfo.As.WRAPPER_OBJECT)
```
we tell our encode/decode methods to add the class name as a wrapper object, that is:
```json
{
  "pt.dinis.common.messages.user.LoginRequest":
  {
    "name":"name",
    "password":"pass"
  }
}
```
Actually, this is very ugly and we override this by a JsonTypeInfo.Id.CUSTOM method, that will be described in **MessagesIdResolver** as indicated by the other annotation
```java
@JsonTypeIdResolver(MessagesIdResolver.class)
```

## The custom resolver

All messages are in a hierarchy rooted by the **GenericMessage**, which is also how it is kept on the filesystem, all files are in subfolders of the folder where **GenericMessage** is.
Then, for any message that we sent, we erase the common path. 
And for any message that we receive, we write back the common path, keeping the name short.

The **MessagesIdResolver**:

```java
package pt.dinis.common.messages;
import com.fasterxml.jackson.annotation.JsonTypeInfo;
import com.fasterxml.jackson.databind.DatabindContext;
import com.fasterxml.jackson.databind.JavaType;
import com.fasterxml.jackson.databind.jsontype.TypeIdResolver;
import com.fasterxml.jackson.databind.type.TypeFactory;
import com.fasterxml.jackson.databind.util.ClassUtil;
import java.io.IOException;

public class MessagesIdResolver implements TypeIdResolver {
    private static final String MESSAGE_PACKAGE = GenericMessage.class.getPackage().getName();
    private JavaType mBaseType;

    @Override
    public void init(JavaType baseType)
    {
        mBaseType = baseType;
    }

    @Override
    public JsonTypeInfo.Id getMechanism()
    {
        return JsonTypeInfo.Id.CUSTOM;
    }

    @Override
    public String idFromValue(Object obj)
    {
        return idFromValueAndType(obj, obj.getClass());
    }

    @Override
    public String idFromBaseType()
    {
        return idFromValueAndType(null, mBaseType.getRawClass());
    }

    @Override
    public JavaType typeFromId(DatabindContext context, String id) throws IOException {
        Class<?> clazz;
        String clazzName = MESSAGE_PACKAGE + "." + id;
        try {
            clazz = TypeFactory.defaultInstance().findClass(clazzName);
        } catch (ClassNotFoundException e) {
            throw new IllegalStateException("cannot find class '" + clazzName + "'");
        }
        return TypeFactory.defaultInstance().constructSpecializedType(mBaseType, clazz);
    }

    @Override
    public String getDescForKnownTypeIds() {
        return null;
    }

    @Override
    public String idFromValueAndType(Object obj, Class<?> clazz)
    {
        String name = clazz.getName();
        if ( name.startsWith(MESSAGE_PACKAGE) ) {
            return name.substring(MESSAGE_PACKAGE.length() + 1);
        }
        throw new IllegalStateException("class " + clazz + " is not in the package " + MESSAGE_PACKAGE);
    }
}
```

## The other messages

Being, an abstract message, **UserMessage** is not changed:

```java
package pt.dinis.common.messages.user;
import pt.dinis.common.messages.GenericMessage;

public abstract class UserMessage implements GenericMessage {
    public enum AnswerType{SUCCESS, ERROR}
}
```

But **LoginRequest** is not abstract, and therefore we should tell the *encode*/*decode* methods to use the constructor and its arguments, using *JsonCreator* and *JsonProperty*. Exemple:

```java
package pt.dinis.common.messages.user;
import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;

public class LoginRequest extends UserMessage {
    private String name;
    private String password;

    @JsonCreator
    public LoginRequest(@JsonProperty("name") String name, @JsonProperty("password") String password) {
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

Apparently, this would be not necessary if we have *set* methods, but we had decided to avoid them.

Just for the sake of completeness, let us write the **AuthenticatedMessage**, which suffer the exact same transformation:

```java
package pt.dinis.common.messages;
import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;

public class AuthenticatedMessage implements GenericMessage {
     private GenericMessage message;
     private String token;

     @JsonCreator
     public AuthenticatedMessage(@JsonProperty("message") GenericMessage message, @JsonProperty("token") String token) {
          if (message == null) throw new IllegalArgumentException();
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

## The result

The **LoginRequest** message becomes:

```json
{
  "user.LoginRequest":
  {
    "name":"name",
    "password":"pass"
  }
}
```

and the **AuthenticatedMessage** enveloping the LoginRequest;

```json
{
  "AuthenticatedMessage":
  {
    "message":
    {
      "user.LoginRequest":
      {
        "name":"name",
        "password":"pass"
      }
    },
    "token":"token"
  }
}
```

In fact, the library writes one line JSON, but it was formatted here just to clarity.

## Tests

As final remark, we should test if we can encode and decode, therefore we can create a battery of tests:

```java
package pt.dinis;
import junit.framework.Test;
import junit.framework.TestCase;
import junit.framework.TestSuite;
import pt.dinis.common.messages.AuthenticatedMessage;
import pt.dinis.common.messages.GenericMessage;
import pt.dinis.common.messages.MessagesUtils;
import pt.dinis.common.messages.user.*;
import java.io.IOException;

public class JacksonTest extends TestCase {
    public JacksonTest(String testName) {
        super(testName);
    }

    public static Test suite() {
        return new TestSuite(JacksonTest.class);
    }

    public void testLoginRequest() throws IOException {
        LoginRequest message = new LoginRequest("name", "pass");
        GenericMessage newMessage = encodeDecodeObject(message);
        assertTrue(newMessage.toString().equals(message.toString()));
    }

    public void testAuthenticatedLoginRequest() throws IOException {
        AuthenticatedMessage message = new AuthenticatedMessage(new LoginRequest("name", "pass"), "token");
        GenericMessage newMessage = encodeDecodeObject(authenticatedMessage);
        assertTrue(newMessage.toString().equals(message.toString()));
        assertEquals(message.getToken(), ((AuthenticatedMessage) newMessage).getToken());
    }

    private GenericMessage encodeDecodeObject(GenericMessage message) throws IOException {
        String json = MessagesUtils.encode(message);
        GenericMessage genericMessage = MessagesUtils.decode(json);
        return genericMessage;
    }
}
```

In order this to work, all *toString* should be override to include all the items.
In fact, the *toString* of the **AuthenticatedMessage** does not include the token, that's why we test it in separate. 