PeerConnection establish mechanism is one of three significant tasks to do when you want to integrate WebRTC feature. 

First of all we need to connect signaling server via socket.io-client and wait for receive 2 events.

    {
        client.on("id", messageHandler.onId);
        client.on("message", messageHandler.onMessage);
        client.connect(); 
    }

- onId --> called when signaling server sent callId to your client.
- onMessage --> called when Icecandidate connection establish. 

When **onId** called you need to implement "onCallReady" function below.

    public void onCallReady(String myCallId) {
        if (callerId != null) {
                answer(callerId);
        } else {
            call(myCallId);
        }
    }

### Please notice 
**callerId** it not a same **callId**. callId is your signalling id , callerId is a target contact signalling id.
==> **answer()** function call when you have in-comming call from other contact with **callerId**. 
The step you need to do.
- Send "init" message type to signalling server. **Exam** `sendMessage(callerId, "init", null);`

        public void sendMessage(String to, String type, JSONObject payload) throws JSONException {
            JSONObject message = new JSONObject();
            message.put("to", to);
            message.put("type", type);
            message.put("payload", payload);
            message.put("platform", "android");
            client.emit("message", message);
        }

- Start Local media stream.
- Send 'readyToStream' event to signalling server.

        private void readyToStream(String name) {
            JSONObject message = new JSONObject();
            message.put("name", name);
            client.emit("readyToStream", message);
        }

==> **call()** function use when you want to call to other contact. 
Below is the step you need to do.
- Send video call request to chat-server. 

        serverAPIProvider.videoCallRequest(contactId, myRtcCallId, new SimpleListener<JSONObject>() {
            @Override
            public void callback(JSONObject jsonObject) {
                if (jsonObject.getInt("code") == 500) {
                    String message = jsonObject.getString("message");
                    if (irtcCallResponse != null) {
                        irtcCallResponse.CallResponse(false, message);
                    }
                }
            }
        });
    
- Start Local media stream.
- Send 'readyToStream' event to signalling server.
    


    