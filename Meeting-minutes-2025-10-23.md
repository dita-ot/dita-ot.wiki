Attendance: Radu Coravu, John Pashley, Jarno Elovirta, Jason Coleman, Josh Johnson, Chris Papademetrious, John Kirkilis, Brianna Stevens-Russell, Suchitra S

## Item 1: Any updates about prior releases?

Patch release 4.3.5 out this week. Maven build didn't work, Homebrew action failed but somehow PR was created. One of the few things we are confident about with patch releases is that some of the Github Actions will have trouble.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

Due to planned talk about incremental docs at OT Day, Jarno started collecting some of the past work on this. But realized, not sure exactly what environment people would want to run this in. Everyone wants "faster build". But is the goal to get a faster preview? Incremental processing in order to publish to production? Requirements are somewhat different. Asking if anyone on the call has a use case where they would jump on incremental docs
* Chris - not an urgent need but would benefit from it. Have online help collections for 100 tools, maybe 20 books each. In each release, several books change, rest are static. Most of the books are submaps so if we could rebuild the set, and recognize that most of the submaps have not changed.
* John - doc managers have asked about this. Similar situation, asked to support more frequent deliveries, more CI/CD. To do that, doc builds have to be as efficient / lean as the software builds. We have monolithic builds that can take hours when maybe 10% of content has actually changed; it's just spread across the docs. 
* Jarno - in order to support incremental publishing, you would need to keep a lot of the temporary / intermediate files. Otherwise you need to start over with everything. So how do you determine and save that state. And if people are previewing, such as different branches, do you need multiple states? If one branch changes 90% and changes a global state, returning to the latest production content loses everything.
* Chris - the thing that scares me is, how do you handle a top-level variable being handled in subtrees? 15 books haven't changed, but they have a reference to a variable in the root map. 
* Jarno - there are certain changes that basically require throwing out the whole cache. Other changes let you use it. Developing this system is of course rough, mapping specific changes to a need to mark the cache dirty. Maybe over time you realize you can tailor that, and mark less of it dirty for some changes.
* Robert - we've gained a lot of these efficiencies by splitting up our large builds into smaller ones. Incremental for us = we only rebuild the maps that have changed. Works because generally common setup for them all, reused libraries, and a post-processor that stitches them together after the fact into a unified TOC for our site.
* Chris - wonder if we could get some of this benefit with parallel processing?
* Jarno - XSLT generally yes, but in some cases cannot. Have found it doesn't really help a lot because a lot of things are IO bound. Also due to age of project, some things are built on top of Sax and some are built on top of Saxon. If everything was build with the trees used by Saxon, could take more advantage.
* Chris - Have tested, but parallel processing isn't saving as much as expected.
* Jarno - have had times in the past where a lot of time is spent coding something that you expect to make a build faster, and in the end it just doesn't. Expectations can be a problem, and don't always match reality.
* Chris - just feels like there is a bottleneck somewhere that we haven't found; if we could find that and address it we might get a lot of benefit.
* Jarno - would be nice if we could have some sort of built-in functionality that tells how long each step is taking, in milliseconds. Then we'd be able to gather info, which part of processing is slow, and direct efforts at that. Often you might expect that parallel processing or incremental builds is the solution, but it might be that making one part of the build faster is good enough.
* Chris - related discussion here about getting that timing info: https://github.com/orgs/dita-ot/discussions/3995
* Jarno - ideally verbose log should have that info in a way that's easy to extract. Or print out stats at the end, it printed X files, took Y milliseconds for each step, etc.

Jarno - another question for people on the call. May be something that Robert and I disagree on. For those with DITA source - do you ever use the Composite DITA docs, where root element is `<dita>`.
* Robert's group now uses it heavily.
* Robert goes into the history of it (originally created for help with migration, and often used for conref libraries). But we are using it as a way to help migrate out of over-use of chunking.
* Jarno - views it sort of as a way to reference a directory of topics. There's not a root topic. Hard conceptually to think of there being a "first". It's difficult to support this across DITA-OT, lots of exception coding. 
* Fair bit of discussion about why you might use these. The discussion all came about from Jarno's work on chunking, where everything gets rather complex rather quickly. Chunking is the only place we _produce_ these during processing, but we also need to be able to take them as input.

## Item 3: Doc updates and plans

If not covered above

## Item 4: DITA-OT Day 2026 Brussels

https://www.oxygenxml.com/events/2026/dita-ot_day.html#dita-ot2026_agenda

Several sessions already planned, but still room for more submissions

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
