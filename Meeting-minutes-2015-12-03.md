== Meeting Minutes template ==

Attendance: Kris, Eric, Robert, Roger, Eliot, George

**Item 1: Any updates about prior releases?**

Not at the moment

**Item 2: DITA-OT 2.2 status and updates**

Released in Munich.

Still some concerns about why `bin/ant` is not working in 2.2, as it did in 2.1 and 2.0.

Considering a "retrospective" meeting about 2.2, in the Agile Development sense. May be combined with our next status meeting or may set up something separate.

**Item 3: Future release plans**

Tentative plans: 2.3 mid year. Primary (official?) goal is to finish off any missing DITA 1.3 support. Robert is also continuing work on NLS support in PDF, only 6 languages left to bring it up to parity with XHTML, hoping to finish those soon (still missing from the open pull request: Korean, Traditional Chinese, Urdu, Vietnamese, Mongolian, Kazakh). 

More tentative plans: 3.0 end of year, where we can break backwards compatibility as needed. Not sure what plans are in place for that (or maybe already in progress) beyond a change to modernize the `i18n` step in PDF.

**Item 4: Doc updates and plans**

Several ideas came out of Munich that Roger would like to pursue. Would like to get some of our basic "how to contribute" stuff out somewhere - how we use git to add changes to docs. Have some backlog items in docs that are a bit hidden now, should probably be in the issues tracker. Idea from Kristof, to tag some of those issues to let new contributors know where to look, like the good-first-bug tag. Also some interesting ideas from the Write the Docs meeting in Berlin. Another item on to-do list, a separate docs call to go into greater detail and perhaps not scare off potential contributors who are put off by all the development talk.

**Item 5: DITA-OT Day 2015**

Back from Munich. DITA-OT day seems to have been a success. Have been working on post-processing of recordings / presentations, expect that recordings will be up tomorrow (private for now, for review before they are made public). 

Once again, many thanks to George and Oxygen for the original DITA-OT Day idea, and for making it happen.

**Item 6: Other topics**

George has been busy looking into the DITA-OT project, examining old XSLT files. Some have been there since 1.0 with little or no attention. May be removing some of those files rather than updating. Also questions about minor cleanup - should pull requests be submitted? Lots of discussion, no clear rule, but generally yes. Rule of thumb, avoid a single pull request to fix spelling in a comment. But if you find a bunch of comments in a Java program and they are wrong - yes, submit the pull request.

Radu asks about pull requests - some have been open for a long time. Should they be closed out if not accepted? Robert wonders what the normal policy is / should be here: if a feature is useful, but not appropriate for core toolkit, keeping the PR open makes it easier to find, but also makes it harder to see what is new / what should be evaluated. Leads to a long discussion of similar concerns with the issues backlog, maybe we should pick some of those to go on the agenda for these calls and try to come to resolution - or assign people to look through a group of them. Eero has been the best about this over last couple years, helping to evaluate issues / close out duplicates or obsolete items, but many of us could help out.