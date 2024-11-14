Attendance: Robert Anderson, Radu Coravu, John Pashley, Jarno Elovirta, Julien Lacour, Jason Coleman, Josh Johnson, Lief Erickson, Guillaume Delory, Roger Sheen, Peter Shepton, Chris Papademetrious, Brianna Stevens-Russell, John Kirkilis, Frank Wegmann

## Item 1: Any updates about prior releases?

Have one security patch possible -- package bump to commons.io. It's not just a (hotfix) update to commons, it's a minor version update. 

We do have a few other reported issues that folks could pick up. Should go against branch `hotfix/4.2.4`.

Release automation not working now because some of the keys in github need to be regenerated.

Radu notes that there are a couple of items we could include fixes for -- Julian gives background on a couple of items:
https://github.com/dita-ot/dita-ot/issues/4525
https://github.com/dita-ot/dita-ot/issues/4528

Chris also working on a fix for html5 metadata attribute groups. Mostly working
https://github.com/dita-ot/dita-ot/issues/4488#issuecomment-2470722669

Radu also describes a Xerces bug with too many entities (billions of laughs) that eats up CPU. Problem that can be fixed with a security manager on Xerces parser. Details: https://github.com/dita-ot/dita-ot/issues/4542

Chris asks about:
https://github.com/dita-ot/dita-ot/issues/4493
Fair bit of discussion, but does not seem like it's really a bug in DITA-OT

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Jarno has been working on Bookmap support for PDF templates. Using Chicago Manual of Style as a reference.

Continued discussion from several earlier meetings about templates / setup -- the `dita init` idea.

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

Not too many updates. Looking at PDF theme updates for bookmap, to see how we can use that in the PDF we generate. This may also lead to continued looks at the top-level organization of our docs.

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day 2025

Have several presentation submissions, though not as many as last year. Would like to see more people registering. Should be posting a preliminary agenda soon, hoping this will drive up interest.

Considering a panel / discussion session about how people use the toolkit. Could also build on discussion of `dita init` for common patterns. 

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
