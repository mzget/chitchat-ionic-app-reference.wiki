PeerConnection establish mechanism is one of three significant tasks to do when you want to integrate WebRTC feature. 

First of all we need to connect signaling server via socket.io-client and wait for receive 2 events.

    {
        client.on("id", messageHandler.onId);
        client.on("message", messageHandler.onMessage);
        client.connect(); 
    }

- onId --> called when signaling server sent callId to your client.
- onMessage --> called when Icecandidate connection establish. 

When **onId** called you need to implement "onCallReady" function below

    public void onCallReady(String myCallId) {
        if (callerId != null) {
            try {
                answer(callerId);
            } catch (JSONException e) {
                e.printStackTrace();
            }
        } else {
            call(myCallId);
        }
    }

### Please notice 
**callerId** it not a same **callId**. callId is your signalling id , callerId is a target contact signalling id.
