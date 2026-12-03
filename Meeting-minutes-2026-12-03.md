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

If not covered above

## Item 4: Community activities

If not covered above

## Item 5: DITA-OT Day 2027 Helsinki

Plans and discussion: https://www.oxygenxml.com/events/2027/dita-ot_day.html

## Item 6: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
