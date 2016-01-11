For handle "VOIP" feature. We need WebRTCService class for manage background job, voip events etc.  

The WebRTCService class need to implemented "IRTCListener" interface that force you to handle some abstraction method like this
    
    {
        onVideoCall(dataEvent);
        onVoiceCall(dataEvent);
        onHangupCall(dataEvent);
        onTheLineIsBusy(dataEvent);
    }