## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol for description of request and response objects.

### API versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses instead of minor versioning the whole API is there to provide a greater flexibility. Each time a modification has to be introduced, it can be done within the scope of the argument list of a single method. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients.

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client.

### Language codes
**TODO:** Write which codes are used to represent the languages.

### Examples in this document
A whole JSON-RPC 2.0 Request object.
`
{  
    "jsonrpc" : "2.0",  
    "id" : 123,  
    "method" : "search",   
    "params" : {  
        "query" : "ik honger",  
        "from" : "nld",  
        "to" : "eng",  
        "paginate" : 15,  
        "indirect" : true,  
        "ver" : 1  
    }  
}
`
Fields "jsonrpc", "id", "method", "params" and "result" are covered by [JSON-RPC 2.x specification](http://www.jsonrpc.org/specification). They are considered to be a part of "the header" and are not going to be included into the examples in this document. Hence:
`
        "query" : "ik honger",  
        "from" : "nld",  
        "to" : "eng",  
        "paginate" : 15,  
        "indirect" : true,  
        "ver" : 1  
`


## API reference
### Search()
##### --> Parameters:
**query** [string] - A string to be used as a search query by the server. Cannot be empty!  
**from** [string]  - Source language code. The language of the query string. Default value: "eng".  
**to** [string] - Destination language code. The language to translate the found results to. Default value: "eng".  
**paginate** [int] - Number of the page to display (see ["Pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification#pagination)). Default value: 0. I.e. the first page.  
**indirect** [boolean] - Should the indirect translations be displayed or not? **TODO**: add a reference to a place, where the indirect translations are explained.
**ver** [int] - version of the method.

##### --> Example:
`
        "query" : "ik honger",
        "from" : "nld",
        "to" : "eng",
        "paginate" : 15,
        "indirect" : true,
        "ver" : 1
`
##### <-- Parameters:

**sentences** [array] - array of the sentence objects
* **text** [string] - The sentence itself.
* **lang** [string] - The language code.
* **sent_id** [int] - ID of the sentence in the Tatoeba DB.
* **direct** [array] - array of the direct translations
+ * **text** [string] - The sentence itself.
+ * **lang** [string] - The language code.
- * **sent_id** [int] - ID of the sentence in the Tatoeba DB.

**ver** [int] - version of the method.

 The unordered nested lists seem in this wiki seem to be hard to make. Giving up for tonight.
