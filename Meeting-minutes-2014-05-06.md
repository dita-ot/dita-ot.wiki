Attendance: George, Radu, Kris, Frank, Robert, Eliot, Jarno, Eric

**Item 1: 1.8 release status**

1.8.4 still the latest version posted. Have a few fixes in 1.8.5 stream but haven't planned a fixpack yet. Radu found one bug that should go on, but other than that nothing new. Jarno has a few things have been fixed in 2.0 but not in 1.8, would need somebody to port them.

**DITA-OT 2.0 status and updates**

Milestone 3 released early last week. Still doesn't have 1.3 DTDs, but can manually add them and have it work; hope to have those in Milestone 4. Contains support for new XML and Highlighting domain updates. Doesn't have the biggies branch-filter, scoped keys. Not sure about same-topic linking syntax (may have been in M2), but it is in M3.

Eliot asks about anything in DTD catalogs that would make it easier? Maybe if there were 2 catalogs, one version-specific, one not, would let you work with 1.2 as the default but also have 1.3. Eliot to consider.

FAQ now has a number of items, need to polish off and publish. Probably in the 2.0 docs for now, that would be removed from the final 2.0 docs. Also promote on dita.xml.org, and email the various lists. Additional suggested questions from those on this call? Question about support for markdown, question about the "client" package.

Jarno has changed the default HTML to be a bit more like docbook, rather than something that requires / expects a frameset ([#1674](https://github.com/dita-ot/dita-ot/issues/1674)). Now - when you create the HTML, you get the index.html which has the map title and TOC. Unlike the old, TOC opens in same window. Old output still available if you wish.

Jarno started to work on a new design for generated text ([#1188](https://github.com/dita-ot/dita-ot/issues/1188)), since we have two different ways of doing it (one for PDF, one for all others). PDF is more capable for working with variables. General design will be similar to PDF, each file contains one language/region, and configuration files that pull it in. May want new vocabulary for the elements in the string files, get them into DITA-OT namespace. Played around with the idea of storing the string files as a specialized DITA topic; nifty but adds overhead/complexity, may not be worth it.

Couple of things Robert would like to work on soon for 2.0:
* Adding an accessibility fix for the "File > New" type markup that comes out of the menucascade (learned from accessibility talk at CIDM). The > character is ASCII-Art and needs title text.
* Plain text transform that is based on the current troff code 

**CIDM Discussion and outcomes**

CMS/DITA meeting last week had a panel discussion on DITA-OT (project status, 2.0, wide ranging discussion). Thoughts / comments from that panel and other hallways discussions:
* Should create a list of things that people can do to get involved (short or longer term). The issue tracker is one place, but we should explicitly point that out (anything tagged "bug" and "P3" is something useful that probably isn't being worked on). Can also come up with other ideas for short term coding projects.
* Kris has a backlog for Doc help (see below); should review it and bring up to date, may have additional ideas.
* Robert intends to be more vocal with project promotion; CIDM may also be able to help Robert get the word out.

Eliot thought it was interesting: nobody complained about PDF output that he heard, at the conference. Not entirely sure why. Speculation, people have just come to accept it? Or - Leigh's book has relieved some of that pressure? Or - so many people have their customizations in place, not such a concern (not so many first-timers)? Kris would be happy to put a better looking style in, just need to figure out the how/what might break/what to use.

Some ideas about creating plug-ins, better PDF, similar: where do people put them, what is shipped with the OT, etc? Kris suggests PDF flyer as a sample style (maybe a new transform type?) Not sure how much of the current style people find useful? If we changed the default, would it break some of the crazier customizations out there? Tough questions. A few things nobody wants, from Kris: the finger next to notes. The chapter mini-toc. Pink text for draft comments. The current header/footer. Navtitle showing up with draft output. All want logo on front page.

Raises question of how to set customizations. Don't want to create 100 very specific parameters to build (style DL like this, style table like this, ...) So what is the best way to integrate those? That's an entirely different audience, question for, than the "Just make the default look better" issue that is more relevant for first contact.

Related: would be really nice to create a better set of samples. Came up in the panel, Joe Gollner commented that they've made a couple of attempts to come up with samples that are quality, complete, interesting, but not silly - the task is harder than it sounds. Eliot offered that maybe some of his samples from his book could be used - designed to be not silly, not too contrived - as long as his name could stay attached.

**Doc updates and plans**

Need to have a list of doc impacts from 2.0 so far (this milestone and previous).

https://github.com/dita-ot/dita-ot/wiki/Backlog-for-the-DITA-OT-documentation

**Other topics?**

...