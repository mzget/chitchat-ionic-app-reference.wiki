Most of **Stalk service api** implement request/response for get somethings but it not return data for you it will return only [HTTP code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Response_codes) and you need to pub/sub for specific api events to receive the data.

Please see list of events from "spartanEvents.ts"

**Best practice for Stalk architecture and data flow.**

![Stalk application architecture.](https://drive.google.com/open?id=0B1n5kCEWJ0PzZnNRQmt1S0hfc0U)