## Preface
Tatoeba API uses JSON-RPC 2.0 as a protocol for description of request and response objects.


### API versioning
Each request and response must contain a version field:
`... , "params":{"ver":1, ...},...`
Versioning methods and responses instead of minor versioning the whole API is there to provide a greater flexibility. Each time a modification has to be introduced, it can be done within the scope of the argument list of a single method. The server must be aware of all the previous versions and must be able to execute the older versions of the methods in order to maintain the backward compatibility with the outdated clients.

### Pagination
Whenever a processed query generates a long list of results, not all the results are sent back to the client.


## API reference
### Search()
##### Parameters:
**query** - A string to be used as a search query by the server. Cannot be empty!
**from** - Source language. The language of the query string. Default value: "eng".
**to** - Destination language. The language to translate the found results to. Default value: "eng".
**paginate** - Number of the page to display (see "Pagination"). Default value: 0. I.e. the first page.
**indirect** - 
**ver** - 

asdfasdf sadf 