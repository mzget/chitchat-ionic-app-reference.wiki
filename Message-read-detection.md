### Message read detection

 <Tell a message who read it.>

**When user still joining in chat room.**

    1. When new message come and app is run in foreground.
        **->** Update only new once message.

    2. When new message come and app is run in background. 
        **->** When app is resume call update message chunk.
    
**When user not joining chat room.**

    1. When user enter chat room and seeing some records. 
        **->** Call update message chunk.

### Who read my message.

There are some method to know how many or who read your message.

    1. Get message from server.
        When you join room success you need to call "updateWhoReadMyMessages" function. 
    And then server will sent you for some record of readers info.

    2. Server sent message to you.
        In some case server never sent message to you perhaps you are not online or not joining room. 
    Thus you need to get message readers manual from server.