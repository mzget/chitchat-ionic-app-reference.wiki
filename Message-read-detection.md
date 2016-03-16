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