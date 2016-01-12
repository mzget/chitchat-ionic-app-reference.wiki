**PeerConnection establish mechanism** is one of three significant tasks to do when you want to integrate WebRTC feature. 

First of all we need to connect signaling server via socket.io-client and subscribe for receive 2 events.

    private Socket client;
    public void sendMessage(String to, String type, JSONObject payload) {
        JSONObject message = new JSONObject();
        message.put("to", to);
        message.put("type", type);
        message.put("payload", payload);
        message.put("platform", "android");
        client.emit("message", message);
    }

In **WebRtcClient** constructor we need to init socket-client.
    
    {
        client = IO.socket(host);
        client.on("id", messageHandler.onId);
        client.on("message", messageHandler.onMessage);
        client.connect(); 
    }

For handling socket message we implement "MessageHandler" Class like this.

    private class MessageHandler {
        private HashMap<String, Command> commandMap;

        private MessageHandler() {
            this.commandMap = new HashMap<>();
            commandMap.put("init", new CreateOfferCommand());
            commandMap.put("offer", new CreateAnswerCommand());
            commandMap.put("answer", new SetRemoteSDPCommand());
            commandMap.put("candidate", new AddIceCandidateCommand());
        }

        private Emitter.Listener onMessage = new Emitter.Listener() {
            @Override
            public void call(Object... args) {
                JSONObject data = (JSONObject) args[0];
                try {
                    String from = data.getString("from");
                    String type = data.getString("type");
                    JSONObject payload = null;
                    if(type.equals("init")) {
                        mListener.onInit(data.getString("platform"));
                    }
                    else {
                        payload = data.getJSONObject("payload");
                    }

                    // if peer is unknown, try to add him
                    if(!peers.containsKey(from)) {
                        // if MAX_PEER is reach, ignore the call
                        int endPoint = findEndPoint();
                        if(endPoint != MAX_PEER) {
                            Peer peer = addPeer(from, endPoint);
                            peer.pc.addStream(localMediaStream);
                            commandMap.get(type).execute(from, payload);
                        }
                    } else {
                        commandMap.get(type).execute(from, payload);
                    }
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        };

        private Emitter.Listener onId = new Emitter.Listener() {
            @Override
            public void call(Object... args) {
                String id = (String) args[0];
                mListener.onCallReady(id);
            }
        };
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

When **onMessage** called you need to implement "onInit" function.

    public void onInit(String platform) {
        if (platform.equalsIgnoreCase("web")) {
            //To do.
            - Start Local media stream.
            - Send 'readyToStream' event to signalling server.
        }
    }

### Please notice 
**callerId** it not a same **callId**. callId is your signalling id , callerId is a target contact signalling id.
==> **answer()** function call when you have in-comming call from other contact with **callerId**. 
The step you need to do.
- Send "init" message type to signalling server.
 **Exam** `socket.sendMessage(callerId, "init", null);`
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
    


    