Most of **Stalk service api** implement request/response for get somethings but it not return data for you it will return only [HTTP code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Response_codes) and you need to [Pub/Sub](https://msdn.microsoft.com/en-us/library/ff649664.aspx) for specific api events to receive the data.

Please see list of events from "**ServerEventListener**" abstraction class.

**Best practice for Stalk architecture and data flow.**

![](https://github.com/mzget/stalk-ionic-sample/wiki/STALK APP ARCHITECTURE.png)