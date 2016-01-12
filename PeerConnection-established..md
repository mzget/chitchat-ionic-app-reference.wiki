PeerConnection establish mechanism is one of three significant tasks to do when you want to integrate WebRTC feature. 

First of all we need to connect signaling server via socket.io-client and wait for receive 2 events.

    {
        client.on("id", messageHandler.onId);
        client.on("message", messageHandler.onMessage);
        client.connect(); 
    }

- onId --> called when signaling server sent callId to client.
- onMessage --> called . 