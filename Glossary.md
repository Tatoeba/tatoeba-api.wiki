Term | Definition
-----|-----------
**The API** | The API is the set of functions, implemented on the server.
**The protocol** | The definition of data structures we use to pass back and forth through the API. Mostly it is about the format of the responses.
**A packet / message** | Both terms refer to one unit of data exchange: either a request or a response.
**The header** | A packet (or a message) has the fields, defined by [JSON-RPC 2.x spec](http://en.wikipedia.org/wiki/JSON-RPC). They are "jsonrpc", "id", "method", "params" and "result". These fields are considered to be "the header". 
**local db / offline db** | These two are synonims and they both refer to the SQLite DataBase, running on an Android device.