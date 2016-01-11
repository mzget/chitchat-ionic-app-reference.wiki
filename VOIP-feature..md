**WebRTCService.**

For handle "VOIP" feature. We need **WebRTCService** class for manage background job, voip events etc.  

The **WebRTCService** class need to implemented "**IRTCListener**" interface that force you to handle some abstraction method like this
    
    {
        onVideoCall(dataEvent);
        onVoiceCall(dataEvent);
        onHangupCall(dataEvent);
        onTheLineIsBusy(dataEvent);
    }

- **onVideoCall** listener called when someone incoming video-call to you.
- **onVoiceCall** listener called when someone incoming voice-call to you.
- **onHangupCall** listener called when your contact is hangup call.
- **onTheLineIsBusy** listener called when target contact you calling is not available. 

**WebRTCClient.**

The most of native "WebRTC" core API that you need to handle them all. To manage peer-connection established, media streaming configuration and data channels. 
**WebRTCClient** that created for this job. 

- Connecting to signaling server, And [Manage PeerConnection established via signaling server](https://github.com/mzget/stalk-ionic-sample/wiki/PeerConnection-established.)
- Receive rtcCallId from signaling server.
- Start and setup local media steam.
- Send video call request to contact via **ServerAPIProvider.videoCallRequest** that require 3 params(token, targetId, rtcCallId).  