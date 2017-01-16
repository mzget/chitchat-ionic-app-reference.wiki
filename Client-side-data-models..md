### A data models document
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

```javascript

Edited 23/9/2015 Database Model. added who_readed_message information.
User documents  {
_id :
displayname :
username :   
password :
firstname :
lastname :
tel :
mail :
image:
role : { personnel = 0, section_chief =1 , department_chief = 2, division_chief = 3, admin = 4 }
department :
jobLevel : { 
employees = 0, //Individual Contributor,
    	junior = 1, //Professionals, 
    	senior, //Managers and Senior Technical Professionals,
    	directors, //Directors,
    	vice_president //Vice President,
}
jobPosition :
status :
roomAccess : [{ roomId: String, accessTime: Date }]
memberOfRoom : [string]
favoriteUsers: [ string ] // user_id
favoriteGroups: [ string ] // room_id
closedNoticeUsers :  [string]
closedNoticeGroups : [string]
deviceTokens : [string]
    }

Room  Documents. {
_id :
nodeId :
type : { organizationGroup = 0 , projectBase = 1, privateGroup = 2, privateChat = 3 }
members : [ {
id :
role : 
	joinTime :
status :
jobPosition : 
}]
name :
image :
description :
createTime :
status : { active = 0, disable = 1, delete = 2 }
}

 Message Documents.  {
id :rid :
type : { Text = 0, Image = 1, Video = 2, Voice =3 }
body :
duration:
resolution:
sender :
createTime :
reader :  string[ ] // id of members
meta: {
    duration: string;
    thumbnail:string;
    name: string;
    mimeType: string;
    size: string;
}
}
```