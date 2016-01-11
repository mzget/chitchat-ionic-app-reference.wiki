**A data models document**.
https://docs.google.com/document/d/1edf2meQSjElFnvWqdKT2PBxD1L_1Sf_Pq2yhTl7L9lQ/edit?usp=sharing

**For single team or company** a data models has some simple collections below.

**Users collection** for keep employee information involved a team or company.

**Rooms Collection** for keep a group information, members_id and active status. 

**Message Collection** for keep a message details, type, meta for specific message_id. 

Three data collections above same like server-side used. But client-side we need to store **"UnreadMessageMap"** object to persisted data layer.

**UnreadMessage Model** for store unreadMessage info of rooms like count, last message info. 

    public class RealmUnreadMessage extends RealmObject {
        @PrimaryKey
        private String rid;
        private int count;
        private RealmUnreadMessageBody message; 
    }