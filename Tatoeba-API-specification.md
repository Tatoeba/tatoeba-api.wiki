## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol.

### API versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses is there to provide a greater flexibility. Each time the argument list of a method is modified, the version of the method has to be increased by one. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients. The version of response returned by the server has to match the version of the request sent by the client. 

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client. The client has to specify a page of results to be returned. If no page is specified, the first page (number 0) is returned. **TODO:** How do we define the length of a page?

### Language codes
**TODO:** What particular codes are used to represent the languages?

### Examples in this document
A whole JSON-RPC 2.0 Request object.
~~~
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
~~~
Fields "jsonrpc", "id", "method", "params" and "result" are covered by [JSON-RPC 2.x specification](http://www.jsonrpc.org/specification). They are considered to be a part of "the header" and are not going to be included into the examples in this document. 

Hence:
~~~
        "query" : "ik honger",  
        "from" : "nld",  
        "to" : "eng",  
        "paginate" : 15,  
        "indirect" : true,  
        "ver" : 1  
~~~


## API reference

### search() request
~~~
        "query" : "ik honger", // string; A string to be used as a search query by the server. 
        "from" : "nld",        // string; the language of the query string, "eng" by default.
        "to" : "eng",          // string; the language to translate results to, "eng" by default.
        "paginate" : 15,       // int; number of the page to display, 0 by default. [1]
        "indirect" : true,     // boolean; should the indirect translations be displayed or not?[2]
        "ver" : 1              // int; version of the method.
~~~
[1] - see ["Pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification#pagination)
[2] - **TODO:** add a reference to a page, where the indirect translations are explained.

### search() response
~~~
        "ver" : 1,
        "sentences" : [
            {
                "text" : "Ik heb honger",
                "lang" : "nld",
                "sent_id" : 134
                "direct": [ 
                    {
                        "text" : "I am hungry",
                        "lang" : "eng",
                        "sent_id" : 43134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 3134
                    }  
                ],
                "indirect" : [ 
                    { 
                        "text" : "I am hungry",
                        "lang": "eng",
                        "sent_id" : 134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 134
                    }  
                ]
            }
            ,
            {
                "text" : "Ik heb honger",
                "lang" : "nld",
                "sent_id" : 134
                "direct": [ 
                    {
                        "text" : "I am hungry",
                        "lang" : "eng",
                        "sent_id" : 43134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 3134
                    }  
                ],
                "indirect" : [ 
                    { 
                        "text" : "I am hungry",
                        "lang": "eng",
                        "sent_id" : 134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 134
                    }  
                ]
            }
            ,
            {
                "text" : "Ik heb honger",
                "lang" : "nld",
                "sent_id" : 134
                "direct": [ 
                    {
                        "text" : "I am hungry",
                        "lang" : "eng",
                        "sent_id" : 43134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 3134
                    }  
                ],
                "indirect" : [ 
                    { 
                        "text" : "I am hungry",
                        "lang": "eng",
                        "sent_id" : 134
                    },
                    {
                        "text" : "I have hunger",
                        "lang" : "eng",
                        "sent_id" : 134
                    }  
                ]
            }
        ]
~~~