**Contacts List Thinking Concept.**

[Home,-Contacts-List.](https://github.com/mzget/stalk-ionic-sample/wiki/Home,-Contacts-List.)


**ChatLogs thinking concept.**

[Chatlogs-Page.](https://github.com/mzget/stalk-ionic-sample/wiki/Chatlogs-Page.)

"**ChatLogsService**" need to implemented some events listener below.
  - **onAddRoomAccess**
  - **onChatData**
  - **onUpdatedLastAccessTime**

and "ChatLogsService" need to trigger first call of "getUnreadMessages()" by "**OnRoomAccess**" data ready event.


**Chatroom Thinking Concept.**

Breaking screen component.
  - Menu items.
  - Message Typing area.
  - Send button.
  - Message Options button. 
    - Sticker Message.
    - Image Message.
    - File Message.
    - Voice Message.
    - Video Message.
    - Location Message.
  - Out-coming message area.
    - Message display.
    - Message time.
    - Message reader count.
  - In-coming message area.
    - Message display.
    - Message time.
    - Message reader count.
    - Sender avatar.
    - Sender name.