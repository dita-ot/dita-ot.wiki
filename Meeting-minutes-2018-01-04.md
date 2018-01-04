Attendance: George Bina, Radu Coravu, Jarno Elovirta, Roger Sheen, Robert Anderson, John Pashley, Lief Erickson, Shane Taylor, Leigh White, Eric Sirois, Bill Gamboa

**Item 1: Any updates about prior releases?**

Nothing in schedule (yet?) as a patch for 2.5.

Several issues opened since 3.0 release, most against 3.0 or 3.0.1: https://github.com/dita-ot/dita-ot/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+created%3A%3E%3D2017-10-30

Robert working on several; focus should really be on the higher priority items (mostly null pointer errors) rather than the one Robert fixed last night / this morning for reltable headers ... got distracted with that one.

Would welcome help from others though.

Radu also points out - should get the German fix from Stefan (Roger will review) and the Eclipse Help JAR update.

Lief asks about branch filtering problems that predate 3.0 -- #2576 is one. Spent a few days trying to refactor content to avoid branch filtering because of these bugs. 

Radu has reported a couple of issues against the markdown / html parsers as well. The one against HTML may already be fixed in 3.0 (may have been an issue with 2.5 level plugins).

Where / when / how to do more promotion of 3.0? Most news from dev team has been on twitter or at DITA-OT Day, which misses much of the audience. Should do a stronger push after 3.0.2 comes out, with expectation it will fix some of the NPE errors. Our user community is often not quick to upgrade anyway, those that tend to upgrade quickly are mostly on this call.

**Item 2: DITA-OT 3.1 Development status and updates**

Nothing in plan at the moment - focus has been on backlog, 3.0, 2.x.

**Item 3: Doc updates and plans, update on documentation call**

Roger and Jarno are meeting today (in person!!!) and working on some longstanding issues with doc builds and website. Set up some linting and code formatting tools for project website; also helps with staging of commits, ensuring new items adhere to conventions. 

Another longstanding issue that's been fixed: Algolia doc search now running on OT docs. Started work last year and had to pause, but with some help from Algolia and Jarno, got it debugged today and updated. Search is much improved, lots of other OS tools / docs use this search engine.

Also resolves an issue Lief had opened late last year, that the older search was broken + returning old results.

**Item 4: Other topics**

...

**Item 5: Backlog discussion**

Time to go through pull requests, issues tracker, determine how to handle open issues.

Radu's got a good starter list for backlog discussion of important issues that are still open (or were as of this issue): https://github.com/dita-ot/dita-ot/issues/2528

Reminder: if you want to scroll through the backlog on your own looking for things to test out or fix, the labels provide a good way to narrow things down. For example, bugs related to chunking (which should never be your first point of entry but shows a nice collection): 
https://github.com/dita-ot/dita-ot/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Apreprocess%2Fchunking+label%3Abug
