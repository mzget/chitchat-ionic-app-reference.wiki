Most of **Stalk service api** implement request/response for get somethings but it not return data for you it will return only [HTTP code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Response_codes) and you need to pub/sub for specific api events to receive the data.

Please see list of events from "spartanEvents.ts"

    module absSpartan {
    export interface IChatServerListener {
        onChat(data);
        onLeaveRoom(data);
        onRoomJoin(data);
        onMessageRead(dataEvent);
        onGetMessagesReaders(dataEvent);
    }
    export interface IFrontendServerListener {
        onGetMe(dataEvent);
        onGetCompanyInfo(dataEvent);
        onGetCompanyMemberComplete(dataEvent);
        onGetPrivateGroupsComplete(dataEvent);
        onGetOrganizeGroupsComplete(dataEvent);
        onGetProjectBaseGroupsComplete(dataEvent);
    }
    export interface IRTCListener {
        onVideoCall(dataEvent);
        onVoiceCall(dataEvent);
        onHangupCall(dataEvent);
        onTheLineIsBusy(dataEvent);
    }
    export interface IServerListener {
        onAccessRoom(dataEvent);
        onUpdatedLastAccessTime(dataEvent);
        onAddRoomAccess(dataEvent);

        onCreateGroupSuccess(dataEvent);
        onEditedGroupMember(dataEvent);
        onEditedGroupName(dataEvent);
        onEditedGroupImage(dataEvent);
        onNewGroupCreated(dataEvent);

        onUpdateMemberInfoInProjectBase(dataEvent);

        onUserUpdateImageProfile(dataEvent);
        onUserUpdateProfile(dataEvent);
    }
    }

**Best practice for Stalk architecture and data flow.**
