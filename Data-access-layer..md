Most of data-model need an object for control access permission of CRUD operation.

**ChatLogDAL.**
ChatLogDAL class for handle CRUD operation of **"UnreadMessage"** objects.
    
    public void savePersistedUnreadMsgMap(final ChatLogService.UnreadMessageModel unreadMsg)
    public RealmResults<RealmUnreadMessage> getPersistedUnreadMessage()
    public void removeAll()
    
**GroupDAL.**
For handle CRUD operation of **"Room"** objects.

    public void savePersistedGroups(final JSONArray groups)
    public void savePersistedGroup(final Group group)
    public void getPersistedGroups(final SimpleListener<RealmResults<RealmGroup>> callback)
    public void removeAll()

**MessageDAL.**
For handle CRUD operation of **"Message"** persistent layer.

    public void removeAll()

**ContactsDAL**
For handle CRUD of **Contacts** persistent layer.