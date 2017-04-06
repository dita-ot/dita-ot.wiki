Attendance: Radu, Jarno, Bill Gamboa, Kris, Lief, Robert, Roger, Shane, Bob

**Item 1: Any updates about prior releases?**

2.4.5 recently released; 2.4.6 now scheduled for April 18, has 3 fixes so far.

So far - more patches for 2.4 than other releases. Seems a good thing, potentially causing lower activity in `develop` branch but not sure. This is likely because of our 3-week rule (patch should go out 3 weeks from first planned fix). 

**Item 2: DITA-OT Development status and updates**

2.5:

* Robert making progress on supporting DITA inside `foreign` contexts. Small item, but important for some cases.
* Also working on DITAVAL list mentioned at previous calls; no code checked in yet but aiming for initial implementation in next week.
* Robert would like to work on updates to "rendering directory" parameter, as discussed in previous meetings -- will be next after DITAVAL list
* Final issue that's Robert's customers have been raising priority on -- if you have topics/maps that link outside of map directory (up-and-over links), and cleverly construct your image references, they can end up outside of your designated output directory. Issue originally opened in December: https://github.com/dita-ot/dita-ot/issues/2550
* Jarno's map-first preprocessing has been checked in -- initial version, hoping to get in 2.5 and have people check it out, so that it can become default in 3.0. To test -- change dependency change from `preprocess` to `preprocess2` (would be nice to have better name). Roger requests that lots of help will be needed for documentation on how to test it / what it means. Extension points in preprocess: some are the same, not sure if we should completely replace. Robert, right now, sort of thinks we should rename them all - the process differs, this will force anybody to think about it and reconsider if the extensions are still in the right spot.


3.0:

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: Other topics**

Jarno's platform work / new #platform channel in Slack

**Item 5: DITA-OT Day 2017**

**Item 6: Backlog discussion**

Time to go through pull requests, issues tracker, determine how to handle open issues.
