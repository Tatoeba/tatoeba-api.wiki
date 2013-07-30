### Tatoeba API Roadmap 2013

 Date           | Objective                    |  Comments
 -------------- | ---------------------------- | ----- 
    Aug, 4th    |  Finalise the API spec       |   
    Aug, 26th   |  Finish the views            |   All the activities should be viewable, however, with no functionality just yet.
    Aug, 26th    |  API on the server          |   The initial server-side implementation of the API.
    Aug, 26th    |  API on the client          |   The initial client-side implementation of the API.
    Sep, 8th     |  Basic search               |   Normal, character-wise search.
    Oct, 6th     |  The first release          |   The initial stable version to be prepared to go live.
    Oct, 27th    |  Fuzzy first release        |   Helps to find the conjugated forms of verbs (maybe not only verbs? There are nouns and adjectives, changing their forms in languages like Russian, Finnish and Estonian)
    Nov, 17th    |  Regex search               |   
  
  
----
### Tatoeba Product Backlog
* Caching mechanism
* Pre-fetching/pre-caching mechanism
* Data source switching: the app should be able to consume both the local DB and the remote DB. **NB!** Consider this when designing the architecture!
* Support for search type ("search type" field in the protocol, corresponding UI elements on the client)