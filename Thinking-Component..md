ChatLogs thinking concept. 

Breaking ChatLogs screen. For single item of chat logs list.
  - Image of chat room.
  - Name of chat room.
  - last message.
  - last message time.
  - unread message count.

The Way to get necessary data. You need to implemented "ChatLogsService" object for handle most of logic and data received. 

"ChatLogsService" need to implemented some events listener below.
  - **onAddRoomAccess**
  - **onChatData**
  - **onUpdatedLastAccessTime**