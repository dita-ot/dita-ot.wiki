Attendance: Radu Coravu, John Pashley, Chris Papademetrious, Robert Anderson, Jarno Elovirta, Lief Erickson, Roger Sheen, John Kirkilis, Frank Wegmann, Julien Lacour, Bob Johnson

## Item 1: Any updates about prior releases?

Update on patch 3.7.1: https://github.com/orgs/dita-ot/projects/30

Quite a few fixes now, including several from outside the core devs, which is nice. Several included from Oxygen developers. 

Open pull requests that target the hotfix branch should be resolved, and then need doc updates (release notes stub already available). Probably do not want to hold the patch too much longer.

Tracking a few items to improve in the docs, not sure if those will make 3.7.1. For example, discussion recently around some parameter descriptions.

## Item 2: DITA-OT 4.0 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/29

Posted to dita-users asking what people would like to change, if they could break things. Responses tended to be less specific, just things they wanted (not related to backwards compatibility).

Thread begins here: https://dita-users.groups.io/g/main/message/46704

(Chris) Discussion of project files which are seeming very promising. Any investment in there would be awesome. Controlling many many deliverables this way. Related tickets:
* https://github.com/dita-ot/dita-ot/issues/3690
* https://github.com/dita-ot/dita-ot/issues/3682
* Would like the ability to use wildcards
* Would like support for multiple input files, ditavals...
* In general we have not had much feedback about project files so good to hear it, and need feedback if we want to improve

Some old pull requests about DITA 2.0 that seem incomplete. 
* Audio and video - Radu notes that we would like to copy the audio/video when local. Need new issue for the item raised here: https://github.com/dita-ot/dita-ot/pull/3652
* We added support for `@specializations` replacing `@domains` but XSLT still refers to `@domains` a couple times. Should it? Uncertain - a lot of the functionality with `@domains` went away and should not be added for the new attribute. Also need new issue for investigation: https://github.com/dita-ot/dita-ot/issues/3440

Question about cross-deliverable peer maps. John notes they are doing some custom processing, generate a database with keys and then use it. Aware issue is that there is no general definition of this, it's really based on how a vendor / tool / customer needs to handle it. But wondering if any new work here. Nothing planned that we are aware of. 

## Item 3: Doc updates and plans

When we talk about software prerequisites for the package, we still talk about ant, saxon, ICU, etc. Old topic that originated back when we had multiple packages and could install piecemeal. Maybe we don't need to do that because just have one package, and that stuff is already there.

Ran into build issues with website dev deploys, javascript updates from Dependabot caused issues. Thanks to Jarno for figuring out what went wrong when one of those broke the build.

Still have a to-do with search, the product Algolia had that we used previously has been discontinued, have pull request open to use the new one but need testing there. Want to try out how some of the options work with the new one.

What's missing from site now that would make it better? Several comments about it working well (thanks!) ... one comment about some headings (or maybe definition terms?) not getting automated anchors like other headings, probably need a bit of investigation.

## Item 4: DITA-OT Gathering

Still in the future...

## Item 5: Other topics

...

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
