****
****
**** 
# This page is outdated and is going to be deleted soon!
Please read [this page](https://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification-2) instead.
****
****
****


## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol.

### API and protocol versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses is there to provide a greater flexibility. Each time the argument list of a method is modified, the version of the method has to be increased by one. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients. The version of response returned by the server has to match the version of the request sent by the client. 

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client. The client has to specify a page of results to be returned. If no page is specified, the first page (number 0) is returned. **TODO:** How do we define the length of a page? For now we could probably just hardcode it on the server as, say, 15 or 20. The server won't keep any client session data, right? :P

### Language codes
The language encoding is [ISO 639-3](http://en.wikipedia.org/wiki/ISO_639-3), which is 3 lowercase ASCII letters. Language encodings are used for two purposes: the language of the UI and the language of each and every sentence. The list is long so it was put in a separate page, but here is a sample:
* "ara" => "Arabic
* "eng" => "English"
* "jpn" => "Japanese"
* "fra" => "French"
and so on.

### Examples in this document
A whole JSON-RPC 2.0 Request object (a packet, a message).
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
### The "id" field 
The "id" field in the examples further in this document has a local scope and should be parsed in the context of the other fields of an object.
~~~
"sentences" : [
	{"id" : 523, ...},
	{"id" : 427, ...},
	{"id" : 922, ...},
	...
]
~~~
Here there "id" identifies each individual sentence object and matches the "id" field in the DB.

## API reference

### search() request
Performs the search of the given key words in the Tatoeba DB.
~~~
        "query": "honger",     // string; A string to be used as a search query by the server. 
        "from" : "nld",        // string; the language of the query string, "eng" by default. 
        "to" : "eng",          // string; the language to translate results to, "eng" by default.
        "items" : [0,15],      // int[]; The range of results to be returned. 
        "indirect" : true,     // boolean; should the indirect translations be displayed or not?[2]
        "ver" : 1              // int; version of the method.
~~~
[1] - See ["Pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification#pagination).  
[2] - **TODO:** add a reference to a page, where the indirect translations are explained.

### search() response
Returns the search results. The key part of the response consists of the array with sentences. 
* Each top-level object contains the "text" field with a sentence, that satisfied the search criteria. 
* Each top-level object might have the "direct" array, filled with the translations of the sentence to the destination language. If no translations were found for the sentence, the "direct" field is left uninitialized.
* Each top-level object might have the "indirect" array, filled with the indirect translations of the sentence to the destination language. If no indirect translations were found for the sentence or the indirect translations were disabled, the "indirect" field is left uninitialized.

~~~
"ver" : 1,
"items" : [0,15],      // int[]; The range of results being returned. 
"total" : 1597,        // int; total number of results    
"sentences" : [
	{
		"text" : "Ik heb honger.", // the first sentence in the results
		"lang" : "nld", // source language, corresponds to the "from" in request.
		"id" : 123 // the DB id of the sentence
		"direct": [ 
			{
				"text" : "I am hungry.", // the first direct translation
				"lang" : "eng", // destination language, corresponds to the "to" in request
				"id" : 234 // int; the sentence ID in the database
			},
			{
				"text" : "I have hunger.", // the second direct translation
				"lang" : "eng",
				"id" : 235
			}  
		],
		"indirect" : [ 
			{ 
				"text" : "I want to eat.", // the first indirect translation
				"lang": "eng",
				"id" : 678
			},
			{
				"text" : "I am starving.", // the second indirect translation
				"lang" : "eng",
				"id" : 789
			}  
		]
	},			
	{
		"text" : "Heeft u honger?", // the second sentence in the results
		"lang" : "nld",
		"id" : 223
		"direct": [ 
			{
				"text" : "Are you hungry?",
				"lang" : "eng",
				"id" : 568
			}
		],
		"indirect" : [ 
			{ 
				"text" : "Do you want to eat?",
				"lang": "eng",
				"id" : 998
			}
		]
	}
]

~~~

### getSentenceDetails() request
Requests details of one sentence, specified by its ID.
~~~
        "id": 8341          // int; the ID of the sentence to be looked up
        "options" : 0x1 | 0x2 // integer; array of bit flags to configure the result.
        "ver" : 1           // int; version of the request
~~~

The "options" field contains an integer, used as a bit array of flags. The following flags are supported:
~~~
direct = 0x01;   // should the direct results be returned or not
indirect = 0x02; // should the indirect results be returned or not

comments = 0x04; // should the comments be downloaded or not. 
                 // will also add "users" to the response, as they are needed for the comments.

/////////////////////////
// Examples:

int options; 
options = 0x0;                            // no translation
options = direct;                         // direct translations only
options = indirect;                       // indirect translations only
options = direct | indirect;              // both direct and indirect translations
options = direct | comments;              // direct translations and comments
options = direct | indirect | comments;   // everything
~~~
  
### getSentenceDetails() response
~~~
        "sentence" : {
			"text" : "Ik heb honger.", // the first sentence in the results
			"lang" : "nld",            // source language, corresponds to the "from" in request.
			"id" : 123                 // the DB id of the sentence
            "direct": [ 			   // the direct translations of the sentence
                {
					"text" : "I am hungry.", 
					"lang" : "eng", 
					"id" : 234 
                },
                {
                    "text" : "I have hunger",
                    "lang" : "eng",
                    "id" : 235
                }  
            ],
            "indirect" : [ 			   // the indirect translations of the sentence (if requested)
                { 
                    "text" : "I am hungry",
                    "lang": "eng",
                    "id" : 134
                }  
            ]
        },
        "comments" : [
            {
                "id" : 134, 					// the comment id in the DB
                "username" : "Peter", 			// the user who left the comment
                "date" : "2011-12-20 13:01:43", // the date of the comment
                "text" : "Yeah. Indeed!"		// the text of the comment
            }
            ,
            {
                "id" : 455,
                "username" : "Jack",
                "date" : "2011-12-21 15:02:21",
                "text" : "Let us review it once again."
            }
            ,
            {
                "id" : 457,
                "username" : "Sander",
                "date" : "2011-12-21 15:03:01",
                "text" : "The topic is closed."
            }
        ],
        "ver" : 1   // int; version of the method.
		
~~~

### fetchWall() request
Requests the content of the wall.
~~~
        "paginate" : 2, // int; number of the page to display, 0 by default. [1]
        "ver" : 1       // int; version of the method.
~~~

### fetchWall() response

**TODO:** On hold as the protocol optimisation  is being discussed.

## Error codes and messages.
**TODO:** Add the error codes and messages. Consider these for starters:
* Sentence (s) not found
* Incorrect method version
* Incorrect language
* Pagination error (page doesn't exist?)
