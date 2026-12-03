Attendance: Radu Coravu, Eliot Kimber, Frank Wegmann, Julien Lacour, Robert Anderson, John, Guillaume Delory, Justyna Hietala, Jarno Elovirta, Eric Sirois, Josh Johnson, Jason Coleman, Roger Sheen, John Kirkilis, Peter,

## Item 1: Any updates about prior releases?

4.4.2 was released in November. Probably the last one until our conference.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/59

Ops board: https://github.com/orgs/dita-ot/projects/39

Would like to delay the release to get more in, for 6 months or so, and make release 5.0. But don't think we should delay that long, which gives us 4.5.

For updates in the release, Jarno has been digging into some edge cases around project files, also looking into iterative resolution in maps (of keys, etc). Lost the test case that was in progress for the iterative design, which is making it tricky to finish off. Then would like to move on to the MDX Metadata update (conversion of markdown with YAML header). 

Jarno has also been helping Robert with spec review / cleanup, and that got us looking into branch filtering. But our implementation seems pretty solid there.

The MathML pull request that has been pending since the conferences last year -- should ask Jason to rebase it on develop, verify it still works, and we can get it in. Jason will do this before our next call.

Eric asks about the latest branch filter updates, and whether they handle `<ditavalref>` at the root level of a bookmap. Some extended discussion here, it is valid in DITA 2.0 but no clear definition of what it would do.

Frank asks about going through our codebase with LLMs - has anyone turned an LLM on it to see if it can find issues? Justyna did this in some way, it found packages that need to be updated. Jarno also suggests that maybe an LLM could go through our issue tracker and find reported issues that have already been resolved.

Frank suggests maybe the DITA-OT Day event should have a session about agents / project view on these, and ... it is there, but Frank declines to take it over as a reward for this suggestion.

## Item 3: Doc updates and plans

Nothing urgent for today.

Roger has been testing with Mintlify and noticed some things that should be reported to Jarno. What's the best format for reporting those - issues in the plugin repo? A bundled report? This covers a lot of trivial items. Issue is good, enhancement proposals are also welcome.

Jarno started refactoring of the preprocessing wiki page. Have talked about replacing it with some other word, not "preprocess". Used something like "common processing". Is that something we might be able to change in docs for next major version? Official rebranding? Could then do something like - document the output from the common processing, so people (/agents) know what is coming out from that. Roger thinks this is a reasonable idea. Jarno is thinking about this for the next major release (5.0), not for the upcoming 4.5.

Similar topic - we've been moving away from the obscure `transtype` in favor of `format`. Jarno realizes we don't use `format` in project files, but should probably allow that.

## Item 4: Community activities

Comtech included the DITA-OT survey in their latest monthly newsletter, which has brought in more responses; should give us enough data to present something useful. 

## Item 5: DITA-OT Day 2027 Helsinki

Plans and discussion: https://www.oxygenxml.com/events/2027/dita-ot_day.html

30 registrations, and 13 presentations. Could still fit lightning talk(s) and maybe one larger talk if we compress some of the others. 

## Item 6: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
