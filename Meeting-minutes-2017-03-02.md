Attendance: George Bina, Bill Gamboa, Bob Johnson, PaulGregory Raj, Leigh White, Robert Anderson, Roger Sheen, Eliot Kimber, 

**Item 1: Any updates about prior releases?**

2.4.4 out this week. 2.4.5 will happen if more fixes go in.

Roger: question about milestones and tagging. Past couple of milestones, had some items assigned to the milestone that didn't end up getting fixed. Wonder about that usage - do we want to assign things that we expect/plan (which might raise expectations), or wait to assign until after it's actually completed? Might be OK to continue with current methods (assign for the one we expect / plan), but be more careful about doing that on anything which doesn't have a good chance of going in.

**Item 2: DITA-OT Development status and updates**

2.5: 

* Jarno hoping to get in map first processing
* Robert working on improved support for `foreign`/`unknown`, with end goal of supporting <mathmlref>, <svgref>
* Robert considering a new parameter such as `args.filterlist`, that would allow more than one DITAVAL file. Have had a version of this in use within IBM for several years; it has proved extremely popular. (Internal version was based on legacy tools and cannot be directly ported to DITA-OT.)
* Leigh - have some suggestions for how PDF figure update pull request
* Robert: contemplating a "render directory" parameter that would allow you to render to a specific area inside the `temp` processing location, so that it could be zipped and thus return a single zip. Useful for something like EPUB or (better) Eclipse output that return a zip, or even for a process that creates multiple output formats and returns them as a zip. Have had to implement this for multiple transforms now and realizing how painful it is today (with so many targets copying documents to `output.dir`, each of those must be overridden).

3.0:

* Make map first processing the default

**Item 3: Doc updates and plans, update on documentation call**

Doc updates in 2.4.4 now reference the latest info about Leigh's updated PDF book.

Doc issue came in a couple days ago from Stefan, who noticed that description of HTML5 parameters has diverged from the "common html based" parameters. This is because HTML5 and XHTML parameters previously used the same code base, but with 2.4 they were split (allowing easier / future changes to HTML5 without any impact to existing XHTML). Previously: had a list of common params, HTML5 specific params, and XHTML specific params. Lots of discussion, including some really ... interesting ... suggestions.

**Item 4: Other topics**

DITA-OT Day October 29: reserved time / location in Berlin, room is rented, event page is up:
https://www.oxygenxml.com/events/2017/dita-ot_day.html

Already have 2 sponsors, Comtech and Icarus Enterprises. Could update dita-ot.org to use the 2017 banner and link. DITA-OT.org is currently linking to 2016 page, which gives access to all recorded sessions; 2017 page does link to that. Roger just updated during meeting so that dita-ot.org links to 2017.

**Item 5: Backlog discussion**

Eliot: issue came in this morning, 1899 othermeta + source metadata should not cascade to child topicref. Any status update on this? Is it obsolete with map-first processing? Robert guesses no, thinks so far that's more about re-ordering the process rather than changing the logic. Robert also thinks that the conflicting spec issues were resolved in 1.3, but will double check.
https://github.com/dita-ot/dita-ot/issues/1899