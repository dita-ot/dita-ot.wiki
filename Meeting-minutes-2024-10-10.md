Attendance: Radu Coravu, Eliot Kimber, Jarno Elovirta, Robert Anderson, John Pashley, John Kirkilis, Brianna Stevens-Russell, Roger Sheen, Chris Papademetrious, Will MacLean, Jason Coleman

## Item 1: Any updates about prior releases?

No patches in progress...

Jarno notes - there was discussion about preprocessing, Stefan started a thread; need more details to try and reproduce. Could result in a useful patch. Discussion at: https://github.com/orgs/dita-ot/discussions/4520

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Ops board: https://github.com/orgs/dita-ot/projects/39

Started a branch for the "init" idea, Roger still needs to get a write-up of ideas for that. Idea for tool should be to walk through an init process with prompts, not to make them know a lot of CLI commands in advance. Still thinking through the preferred UX for this, radio buttons? Selection list? Type in values? A combination of prompting and provided templates? Action from this - Roger to post a discussion item in the github discussion area, follow up and ask for comments from there.

## Item 3: Doc updates and plans

Take some time to go through the tickets that have been coming in over the summer.

We have "Edit this page" button on doc pages. Lets you open and edit the topic you were reading, within Oxygen web author. Radu submitted new issue suggesting content fusion - https://github.com/dita-ot/docs/issues/564

Content Fusion is more advanced than the web author - shows file system, has search available, almost like mini-CMS to give you more than just the topic. Not really the target for that "Edit this page" link today, which is meant to provide the lowest barrier to entry for single-topic fixes from contributors who may not do much with git.

Other issue - idea of adding feedback footer with Oxygen feedback tool: https://github.com/dita-ot/docs/issues/565. Could also provide info about most viewed pages. If we proceed - need to check if it adds cookies, we've avoided using that / avoided tracking users.

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day 2025

Copenhagen in February

Looking for presentation ideas and attendees:
https://www.oxygenxml.com/events/2025/dita-ot_day.html

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.

Chris asks if we should consider a bug-bash release? A release that focuses on getting metrics down, helping to clear out that backlog. Chris could contribute to the XSLT parts of that. 

Other question -- about "passthrough" -- Chris looking for feedback from OASIS, based on discussion item here:
https://groups.oasis-open.org/discussion/dita-comment-question-about-ditaval-passthrough

Driven by goal of run-time filtering... related dita-ot issue is here: https://github.com/dita-ot/dita-ot/issues/4488
