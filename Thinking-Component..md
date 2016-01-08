**Contacts List Thinking Concept.**

Breaking screen components.
  - User Profile.
  - Favorite Groups.
  - Organization Groups.
  - Project-Base Groups.
  - Private Groups.
  - Team Members.



**ChatLogs thinking concept.**

Breaking ChatLogs screen components. For single item of chat logs list.
  - Image of chat room.
  - Name of chat room.
  - last message.
  - last message time.
  - unread message count.

The Way to get necessary data. You need to implemented "**ChatLogsService**" object for handle most of logic and data received. 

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