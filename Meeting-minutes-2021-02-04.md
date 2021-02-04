Attendance: Robert Anderson, Roger Sheen, George Bina, Frank Wegmann, Jarno Elovirta, John Kirkilis, Lief Erickson, Rob Richter, Aaron DaMommio

## Item 1: Any updates about prior releases?

Any patches planned or other concerns about 3.6?

Project board for 3.6.1: https://github.com/orgs/dita-ot/projects/28 

Several open items about in-memory processing but unclear how much that is supported, it was released as more of a "try it out" feature. Should make it work on default stuff like PDF. If you have custom Ant processing, might not be able to support it all. For example, catalog files do not always work.

## Item 2: DITA-OT 3.Next Development status and updates

Project board for next release, 3.7 or 4.0: https://github.com/orgs/dita-ot/projects/27

Chunking. Doing some work on it, test-driven, come up with cases and test them. Trying to run same test cases against both old and new, verify it works. Need to think about things like what does it mean on topichead, topicgroup, etc. Working on "combine" first, then "split". Then try to integrate it so that it's only triggered for the DITA 2.0 maps. Trying to work on small, focused test cases -- a lot of what exists in our repository is rather random, test is not focused, combines lots of aspects of chunking. Future: may want some help designing name generation schemes. 

DITA 2.0 progress lately: changes to copy-to (using resourceid), and changes to alternate titles + navigation titles, trying to simplify how keys are resolved / how titles are declared.

## Item 3: Doc updates and plans

Not too much activity this month. Need to double check some updates from Jason's contributions.

Also on list, need to update some Docker related items; Jarno has some interesting ideas. What if we create a meta topic that links to some existing information in an FAQ type format. "How do I create my XYZ" links to the topic about that, even if the title doesn't match the question -- it has the answer.

Good idea to think about for a while. Might need more than one of these. Interesting idea ... sort of like metadata facets, "This is another way people would ask questions that are answered in this topic". This really seems like a good use case for the new "alternate title" mechanism. Jarno points out it's also conceptually similar to indexing. Lief wonders if this is more an issue for keywords - if you set keywords, searching will get it for you. There is a lot of overlap here. 

Roger likes the idea of this alternate title thing, and we could actually use that to test / show off the feature. That feature is nearly-done but grammar files not baked and in DITA-OT right now.

## Item 4: DITA-OT Day

Maybe someday...?

## Item 5: Other topics

...

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
