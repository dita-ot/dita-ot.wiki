Attendance: George, Radu, Eliot, Kris, Robert, Jarno, Jim

**Item 1: Recent development status status**

Not too many commits lately. Jarno focus on 2.0, Robert / Eliot / Kris focus on OASIS items. 

**Item 2: Preprocess Next**

* Jarno trying to get to state where can commit to main repository, so that can start to test / add functionality that people need. Big change is treating files as URIs, also XSLT 2.0 work. Other optimizations, rewrite, mostly gen-list and debug-filter have been modularized. Brief email discussion with user about new client in version 2 develop branch. 
* Would like to get ready for checkin this month, not sure how much time is available. Not trying to make it 100% compatible / flawless in first pass, so may be better to try to get in, start experimenting. Code has been available in personal hub for 6 months or so, but more likely to have people look if in main hub. Need to work on some of copy-to, once that's done, may move over. 
* Eliot wonders if DITA for Publishers stuff would be useful as part of rewrite; Jarno - not rewriting all, just converting to use the Job Object in a better way. Keeping existing XSLT more or less as-is, just updating to "version 2". Once that's in, can start to migrate to use some of those utilities. For example, path2proj PI, start passing in from outside rather than using PI.
* Jim curious about URI - using built in Java stream mechanism for resolving content? Jarno: can use various methods to retrieve content, could use https, could store in semi or fully parsed form. Basically in sum, trying to get rid of Ant - still used to define order of operations, but leave you more freedom to do else. Jim: We integrated OT internally to our CMS, first thing we did - install custom resolver for XSLT engine, that resolver is call back. Also: we cache the XSLT's, so don't reload. For instance if processing 1000 topics in loop, don't reload. Other thing: used pipeline where tried to have generators / transformers / serializer nodes, they implement sax, allowed us to chain together each step. Then just hacked readers / writers because didn't like that they write their own.

**Item 3: Upcoming 1.8 release**

* Release Candidate coming shortly; final build near end of month.

**Item 4: Documentation changes / needs, and any updates due to coming changes**

**Item 5: Additional topics**
