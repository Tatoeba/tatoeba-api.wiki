## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol for description of request and response objects.

### API versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses instead of minor versioning the whole API is there to provide a greater flexibility. Each time a modification has to be introduced, it can be done within the scope of the argument list of a single method. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients.

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client.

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
Fields "jsonrpc", "id", "method" and "params" are covered by [JSON-RPC 2.x specification](http://www.jsonrpc.org/specification). They are considered to be a part of "the header" and are not going to be included into the examples in this document. Hence:
`
{  
        "query" : "ik honger",  
        "from" : "nld",  
        "to" : "eng",  
        "paginate" : 15,  
        "indirect" : true,  
        "ver" : 1  
}
`


## API reference
### Search()
##### --> Parameters:
**query** [string] - A string to be used as a search query by the server. Cannot be empty!  
**from** [string]  - Source language. The language of the query string. Default value: "eng".  
**to** [string] - Destination language. The language to translate the found results to. Default value: "eng".  
**paginate** [int] - Number of the page to display (see ["Pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification#pagination)). Default value: 0. I.e. the first page.  
**indirect** [boolean] - Should the indirect translations be displayed or not? [**TODO**: add a reference to a place, where the indirect translations are explained]
**ver** [int] - version of the method.

##### --> Example:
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