Attendance: John Pashley, Radu Coravu, Jarno Elovirta, Robert Anderson, Roger Sheen, Justyna Hietala, John Johnson, Aaron DaMommio, John Kirkilis, Chris Papademetrious, Brianna Stevens-Russell, Josh Johnson

## Item 1: Any updates about prior releases?

We have a few fixes and a DITA 2.0 grammar file update ready for 4.4.2.

No reason to hold the release now. Note that we have been getting some pull requests lately that are AI generated; quality so far on those is mixed, some are good and some less so. 

Roger has drafted release notes, need to refresh to get the OASIS grammar file update and check if anything else added late.

John K asks about this fix coming to make profile attribute cascading more consistent with the spec, with profile attributes cascading from map to map and merging into attributes. John notes that some people may rely on the older behavior: https://github.com/dita-ot/dita-ot/pull/4808

* That feature has worked this way a while now, has been broken since 2.0 when the cascade behavior was introduced
* Jarno's preference would be to not have toggles that make OT work the wrong way (against the spec). Can still change the default cascading if you want. There is a comment in the ticket about how to ensure the cascade behavior work closer to the old behavior: https://github.com/dita-ot/dita-ot/pull/4808#issuecomment-6368204190

For the patch - should aim to wrap it up soon and release what we've gotten so far. Chris P passes along thanks to Jarno for a fix related to specialized attributes and passthrough behavior.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/59

Ops board: https://github.com/orgs/dita-ot/projects/39

Version bump is out for lightweight DITA plugin. This is related to the next item -

Jarno has been toying with Mintlify and MDX, has built in profiling attributes, for human or for AI - just those two. 

Jarno has been playing around with keyref resolution in nested maps - there is circular logic under development that ensures circular dependencies are accurately evaluated. This is similar to something Eliot originally envisioned for map resolution. 

Also in general trying to improve on preprocess2, while also working with Roger and Robert on better branding for that process.

Jarno also raises an old PR from Robert that needs to be refreshed so we can merge into develop branch: https://github.com/dita-ot/dita-ot/pull/4580

Discussion about an edge case around branch filtering, where you use `<ditavalref>` without referencing any ditaval file. We don't seem to quite follow the spec today, we assume you have a ditaval file, but spec explicitly allows for one without `@href`. Not sure of priority for fix, would be good to support because it's part of the spec.

Robert gives update on DITA 2.0 progress - getting closer, starting to see the end of the tunnel.

## Item 3: Doc updates and plans

Draft of 4.4.2 release notes is out there, but need to refresh with latest commits.

Roger got annoyed with out of date JS dependencies in the build, for linting and related updates. Working on a setup that should simplify things a bit.

## Item 4: Community activities

Would like to encourage everyone to fill out the DITA-OT Community Survey: https://forms.gle/kv3AMBdBsPJvFvbC9

Justyna has also recently been added as a moderator in DITA-Users group, and is trying to help clear out the backlog of posts requiring approval.

## Item 5: DITA-OT Day 2027 Helsinki

Plans and discussion: https://www.oxygenxml.com/events/2027/dita-ot_day.html

Have 25 registrations, 5 talk proposals (2 of those from this group, expecting 2 or 3 more from this contributor group). Once we have 8+ proposals we can put together a draft agenda and promote that way.

Jarno has a 3-minute lightning talk he would like to consider, if that is acceptable. Would like to talk about features coming in next release.

## Item 6: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
