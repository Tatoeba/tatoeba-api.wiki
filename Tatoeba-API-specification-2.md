## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol.

### API and protocol versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses is there to provide a greater flexibility. Each time the argument list of a method is modified, the version of the method has to be increased by one. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients. The version of response returned by the server has to match the version of the request sent by the client. 

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client. The client has to specify the required range of the results. If no range is specified, an error is returned.

The range is specified by providing the _startIndex_ and _count_:`"items" : [startIndex, count];`, the item with the _startIndex_ has to be included in the returned array.
~~~
"items" : [0, 1];   // this corresponds to the first 2 items of the search results.
"items" : [30, 10]; // this corresponds to the results 30-39.
"items" : [25, 3];  // this corresponds to the results 25, 26 and 27.
~~~
Client is solely responsible for implementing the pagination logic, the server only knows how to provide a specified range of results.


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
		"query": "honger",       
		"from" : "nld",          
		"to" : "eng",            
		"items" : [0,15],        
		"options" : 0x1|0x4, 
		"ver" : 1 
    }  
}
~~~
Fields "jsonrpc", "id", "method", "params" and "result" are covered by [JSON-RPC 2.x specification](http://www.jsonrpc.org/specification). They are considered to be a part of "the header" and are not going to be included into the examples in this document.  

Hence:
~~~
	"query": "honger",       
	"from" : "nld",          
	"to" : "eng",            
	"items" : [0,15],        
	"options" : 0x1|0x4, 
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
Here "id" identifies each individual sentence object and matches the "id" field in the DB.



### Minification
As JSON-RPC is based on JavaScript, the regular JS technique of minifying could be applied to the messages, sent through Tatoeba API.  

Consider the following message:
~~~
	"query": "honger",       
	"from" : "nld",          
	"to" : "eng",            
	"items" : [0,15],        
	"options" : 0x1, 
	"ver" : 1 
~~~  

It could be minified down to this:
~~~
"q":"honger","f":"nld","t":"eng","i":[0,15],"o":0x1,"v":1
~~~    
  
Currently it is suggested that each request and response should have two versions: full (human readable) and minified (optimized for sending). Both server and client should minify the messages before they are sent and de-minify them upon the receiving for the sake of simpler debugging and better readability of the app/server code.

There are two steps to take in order to minify a regular message: 1) use the short aliases for the fields; 2) remove all the unnecessary white-space characters.  

However, the minified versions of the packets in this document still have the white-space characters for better readability.

## API reference

### search() request
Performs the search of the given key words in the Tatoeba DB.
~~~
        "query": "honger",       // string; A string to be used as a search query by the server. 
        "from" : "nld",          // string; the language of the query string, "eng" by default. 
        "to" : "eng",            // string; the language to translate results to, "eng" by default.
        "items" : [0,15],        // [int, int]; Range of the results to display [1].
        "options" : 0x1|0x2|0x4, // bit-flag int; [2]
        "ver" : 1                // int; version of the method.
~~~
[1] - See ["Pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification#pagination).  
[2] - The following options are supported:
~~~
int direct = 0x1;    // include direct translations
int indirect = 0x2;  // include indirect translations
int comments = 0x4;  // include comments
~~~
Include direct translations (0x1) is the default value if no "options" field was provided.

#### Minified search() request
~~~
        "q": "honger",     // query
        "f" : "nld",       // from
        "t" : "eng",       // to
        "i" : [0,15],      // items
        "o" : 0x1|0x2|0x4, // options
        "v" : 1            // ver
~~~

### search() response
Returns the search results. The key part of the response consists of the array with sentences. 
* Each object contains the "text" field with a sentence, that satisfied the search criteria. 
* Each object might have the "direct" array, filled with the IDs of (pointers to) the other sentences, which act as the direct translations for the given one. If no translations were found for the sentence, the "direct" field is left uninitialized.
* Each object might have the "indirect" array, filled with the IDs of (pointers to) the other sentences, which act as the indirect translations for the given one. If no indirect translations were found/requested for the sentence, the "indirect" field is left uninitialized.
~~~
"ver" : 2,
"total" : 214,   // total amount of sentences found .
"sentences" : [
	{
		"text" : "Ik heb honger.",   // the first sentence in the results
		"lang" : "nld",              // source language, corresponds to the "from" in request.
		"audio" : 0,                 // has audio, 0 = no, 1 = yes
		"user" : 789,                // user id (the "owner" of the sentence)
		"id" : 123,                  // the DB id of the sentence
		"direct": [234,235],         // int[]; array of pointers (by id) to the direct translations 
		"indirect" : [678, 789]      // int[]; array of pointers (by id) to the indirect translations
	},
	
	{
		"text" : "I am hungry.",     // the first direct translation
		"lang" : "eng",              // destination language, corresponds to the "to" in request
		"audio" : 1
		"user" : 123,
		"id" : 234                   // int; the sentence ID in the database
	},
	
	{
		"text" : "I have hunger.",   // the second direct translation
		"lang" : "eng",
		"audio" : 1,
		"user" : 456,
		"id" : 235
	},
	
	{ 
		"text" : "I want to eat.",   // the first indirect translation
		"lang": "eng",
		"audio" : 1,
		"user" : 345,
		"id" : 678
	},
	
	{
		"text" : "I am starving.",   // the second indirect translation
		"lang" : "eng",
		"audio" : 1,
		"user" : 123,
		"id" : 789
	},
	
	{
		"text" : "Heeft u honger?",  // the second sentence in the results
		"lang" : "nld",
		"audio" : 1,
		"id" : 223,
		"user" : 567,
		"direct": [568],             // int[]; array of pointers (by id) to the direct translations 
		"indirect" : [998]           // int[]; array of pointers (by id) to the indirect translations 
	},
	
	{
		"text" : "Are you hungry?",
		"lang" : "eng",
		"audio" : 1,
		"user" : 987
		"id" : 568
	},
	
	{ 
		"text" : "Do you want to eat?",
		"lang": "eng",
		"audio" : 1,
		"user" : 123
		"id" : 998
	}	
]
~~~

#### Minified search() response
~~~
"v" : 2,      //ver
"t" : 214,    // total
"s" : [       //sentences
	{
		"t" : "Ik heb honger.",   // text
		"l" : "nld",     // lang
		"a" : 1,         // has audio
		"u" : 123        // user
		"id" : 123        // id
		"d": [234,235],  // direct
		"i" : [678, 789] // indirect
	},
	
	{
		"t" : "I am hungry.",     // text
		"l" : "eng",              // lang
		"a" : 1,                  // has audio 
		"u" : 123                 // user
		"id" : 234                // id
	},
	...
]
~~~


### getSentenceDetails() request
Requests details of one sentence, specified by its ID.
~~~
        "id": 8341                    // int; the ID of the sentence to be looked up
        "options" : 0x1 | 0x2 | 0x4,  // bit-flag int; see the next block for available options.
        "ver" : 1                     // int; version of the request
~~~
The following options are supported:
~~~
int direct = 0x1;    // include direct translations
int indirect = 0x2;  // include indirect translations
int comments = 0x4;  // include comments
~~~
Include direct translations (0x1) is the default value if no "options" field was provided.


#### Minified getSentenceDetails() request

~~~
        "id": 8341               // id
        "o" : 0x1 | 0x2 | 0x4,  // options
        "v" : 1                 // ver
~~~

### getSentenceDetails() response
getSentenceDetails() response contains an array of sentences, each of which may have the "direct" and "indirect" arrays, filled with the IDs of the other sentences. It works the same way as in search() response.  getSentenceDetails() response also contains an array of comments and a complimentary array of users. Each comment is linked to its author through the "user" field, which contains an ID of a user, from the "users" array.
~~~
        "sentence" : [
			{ 
				"text" : "Ik heb honger.", // the first sentence in the results
				"lang" : "nld",            // source language, corresponds to the "from" in request.
				"user" : 123
				"created" : "2013-04-15 01:12:34",   // date created
				"modified" : "2013-06-01 07:14:01",   // date modified
				"id" : 123                 // the DB id of the sentence
				"direct": [985, 781], 	   // int[]; array of pointers (by id) to the direct translations 
				"indirect" : [278] 		   // int[]; array of pointers (by id) to the indirect translations (if requested)
			},   
			{ 
				"text" : "I am hungry.",   // the 1st direct translation 
				"lang" : "eng",
				"user" : 123,
				"id" : 985 
			}, 
			{ 
				"text" : "I have hunger",  // the 2nd direct translation 
				"lang" : "eng",
				"user" : 123,
				"id" : 781
			}, 
			{ 
				"text" : "I am hungry",    // the 1st indirect translation
				"lang": "eng",
				"user" : 123,
				"id" : 278
			}  
         ],
		 
		"users": [ // User ID comes from the DB, "img" links to a userpic.
			{"name": "Jack", "id": 1},   
			{"name": "Ivo", "id": 2},
		],
        "comments" : [
            {
                "id" : 134, 				// the comment id in the DB
                "sentence_id" : 5352                            // sentence id
                "user" : 1, 			        // the id of the user who left the comment
                "created" : "2011-12-20 13:01:43",      // date created
                "modified" : "2011-12-20 13:01:43",     // date modified
                "text" : "Yeah. Indeed!"		// the text of the comment
            },
            {
                "id" : 435,
                "sentence_id" : 5352
                "user" : 23,
                "created" : "2011-12-20 13:01:43",
                "modified" : "2011-12-20 13:01:43",
                "text" : "OKAY"
            }, 
        ],
        "ver" : 1   // int; version of the method.		
~~~


#### Minified getSentenceDetails() response 

~~~
        "s" : [   // sentence
			{ 
				"t" : "Ik heb honger.", // text
				"l" : "nld",            // lang
				"id" : 123,              // id
				"c" : "2013-04-15 01:12:34",  // created
				"m" : "2013-04-15 01:12:34",  // modified
				"u" : 453,               //user
				"d": [985, 781], 	    // direct
 				"i" : [278] 		    // indirect
 			},   
 			{ 
				"t" : "I am hungry.",   // text
				"l" : "eng",            // lang
				"u" : 453,              // user
				"id" : 453,             // id
 				"i" : 985               // indirect
 			}
 		],
            
		"u": [ // users
			{"n": "Jack", "id": 1 }, // name, id,
			{"n": "Ivo", "id": 2 }
		],
        "c" : [
                "id" : 435,
                "sid" : 342352,
                "u" : 23,
                "c" : "2011-12-20 13:01:43",
                "m" : "2011-12-20 13:01:43",
                "t" : "OKAY"
        ],
        "v" : 1   // ver
~~~

### getCommentDetails() request
Requests details of one comment, specified by its ID.
~~~
        "id": 8341                    // int; the ID of the sentence to be looked up
        "ver" : 1                     // int; version of the request
~~~

### getCommentDetails() response
~~~
        "comments" : [
            {
                "id" : 134, 				// the comment id in the DB
                "sid" : 5352                            // sentence id
                "user" : 1, 			        // the id of the user who left the comment
                "created" : "2011-12-20 13:01:43",      // date created
                "modified" : "2011-12-20 13:01:43",     // date modified
                "text" : "Yeah. Indeed!"		// the text of the comment
            },            
            {
                "id" : 455,
                "sid" : 5463,
                "user" : 1,
                "created" : "2011-12-20 13:01:43",
                "modified" : "2011-12-20 13:01:43",    
                "text" : "Let us review it once again."
            },            
            {
                "id" : 457,
                "sid" : 435234,
                "user" : 2,
                "created" : "2011-12-20 13:01:43",
                "modified" : "2011-12-20 13:01:43",
                "text" : "The topic is closed."
            }
        ]
~~~


#### Minified getCommentDetails() response 
~~~
        "c" : [ 
            {
                "id" : 134, 		 // id
                "sid" : 543,             // sentence id
                "u" : 1, 				 // user
                "c" : "2011-12-20 13:01:43", // created
                "m" : "2011-12-20 13:01:43", // modified
                "t" : "Yeah. Indeed!"		 // text 
            },            
			...
        ]
~~~


### getUserDetails() request
Requests a user profile, specified by its ID.
~~~
        "id": 8341                    // int; the ID of the sentence to be looked up
        "ver" : 1                     // int; version of the request
~~~

### getUserDetails() response
~~~
       
~~~

### minified getUserDetails() response
~~~
       
~~~

### getUsers() request
~~~
       
~~~

### getUsers() response
~~~
       
~~~


### fetchWall() request
Requests the content of the wall.
~~~
        "items" : [0,25], // int; number of the page to display, 0 by default. [1]
        "ver" : 1       // int; version of the method.
~~~

#### Minified fetchWall() request 
~~~
        "i" : [0,25], // items
        "v" : 1       // ver
~~~

### fetchWall() response
fetchWall() response contains an array of user names with the corresponding IDs and an array of the wall posts. The posts can be linked to each other by populating the "replies" array with the IDs of the other posts.
~~~
"users": [       // User ID comes from the DB, "img" links to a userpic.
		{"name": "Jack", "id": 1, "img":"http://www.tatoeba.org/img/profiles_36/001.png"},          
		{"name": "Ivo", "id": 2, "img":"http://www.tatoeba.org/img/profiles_36/002.png"},
		{"name": "Sander", "id": 3, "img":"http://www.tatoeba.org/img/profiles_36/003.png"}		
	],
	
"wallPost" : [
	{
		"id" : 00001, 						// the wall post ID in the DB
		"user" : 1, 						// the user who left the comment
		"date" : "2011-12-21 15:06:21",     // the date of the wall post
		"text" : "So how is the work on the API going?",
		"replies" : [242342, 242343]
	},
	{
		"id" : 242342,
		"user" : 2, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Well, I do what I can.",
	},
	{
		"id" : 242343,
		"user" : 3, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Trying to allocate enough time to start.",
	},
	{
		"id" : 00002,
		"user" : 1, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Alright, trying to optimize the posts and maybe even comments and other stuff",
		"replies" : [7776]
	},
	{
		"id" : 7776,
		"user" : 2, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Okay, what is it all about?",
	},	
	{
		"id" : 00003,
		"user" : 3, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Meh",
		"replies" : [7778]		
	},
	{
		"id" : 7778,
		"user" : 2, 
		"date" : "2011-12-21 15:06:21", 
		"text" : "Hello, my name is :)",
	}
]
~~~

#### Minified fetchWall() response 
~~~
"u": [       // user
		{"n": "Jack", "i": 1, "im":"http://www.tatoeba.org/img/profiles_36/001.png"}, // name, id, img          
		{"n": "Ivo", "i": 2, "im":"http://www.tatoeba.org/img/profiles_36/002.png"},
		{"n": "Sander", "i": 3, "im":"http://www.tatoeba.org/img/profiles_36/003.png"}		
	],
	
"w" : [      // wallPost
	{
		"i" : 00001, 						           // id
		"u" : 1, 						               // user
		"d" : "2011-12-21 15:06:21",                   // date
		"t" : "So how is the work on the API going?",  // text
		"r" : [242342, 242343]                         // replies
	},
	{
		"i" : 242342,                    // id
		"u" : 2,                         // user
		"d" : "2011-12-21 15:06:21",     // date
		"t" : "Well, I do what I can.",  // text
	},
	...
]
~~~


## Error codes and messages.
A typical error packet in terms of JSON-RPC looks like this:
~~~
{ 
   "jsonrpc": "2.0", 
   "error": {
   		"code": -32601, 
   		"message": "Method not found"
   }, 
   "id": "1"
}
~~~
The fields "jsonrpc", "error" and "id" are considered to be the "header". For the sake of simplicity the following error packet descriptions will only contain the content of the "error" field.

Hence:
~~~
"code": -32601, 
"message": "Method not found"
~~~
The proposed range of the error codes for the Tatoeba project is -1000..-5000.
For the details on error representation see "5.1 Error object" at [JSON-RPC 2.0 Specification](http://www.jsonrpc.org/specification).

### Sentence not found
The sentence with the given ID could not be found.
~~~
"code": -1010, 
"message": "Sentence not found"
~~~
### Incorrect method version
The method of the provided version was not found.
The field "incorrect_ver" reflects the wrong version, requested by user.
~~~
"code": -1020, 
"message": "Incorrect method version",
"incorrect_ver": 914
~~~
### Incorrect language
The provided language code was not recognized.
~~~
"code": -1030, 
"message": "Incorrect language"
~~~
### Results range error
Two possible reasons for this error:   
1. No results range has been specified (See ["pagination"](http://github.com/trang/tatoeba-api/wiki/Tatoeba-API-specification-2#pagination)).   
2. Invalid range has been specified.   
~~~
"code": -1040, 
"message": "No range or wrong range was requested."
~~~

## Optimization
This section is meant for notes on optimization of the protocol.
