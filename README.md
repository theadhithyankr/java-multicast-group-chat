# Java Multicast Group Chat

Java example of group messaging with UDP multicast sockets.

Open two terminals and use the same multicast address and port in both. The current source sets the multicast TTL to zero, so the example runs on one host.

## Run locally

```sh
javac -d out src/GroupChat.java
java -cp out GroupChat 230.0.0.1 4446
```

Enter a display name and type a message. Use `Exit` to leave.
