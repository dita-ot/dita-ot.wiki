Attendance: Roger Sheen, Lief Erickson, Josh Johnson, John Pashley, Amit Siddhartha, Julien Lacour, Eric Sirois, John Kirkilis, Guillaume Delory, Brianna Stevens-Russell, Peter Shepton, Chris Papademetrious, Jarno Elovirta, Jason Coleman

## Item 1: Any updates about prior releases?

No patches planned, prepping new release

## Item 2: DITA-OT 4.4 Development status and updates

Draft release notes: https://deploy-preview-935--dita-ot.netlify.app/4.4/release-notes/

Project board for next release: https://github.com/orgs/dita-ot/projects/51

Ops board: https://github.com/orgs/dita-ot/projects/39

Focus of release currently seems to be DITA 2.0 related updates, does that seem correct? Yes, seems correct

Robert needs to update the OASIS grammar files, it has a small tweak

Should verify whether other dependencies need to be updated. May be a few new versions, if updating the version also need to update the key in the docs that sets version numbers.

Chris hoping to pull this into 4.4: https://github.com/dita-ot/dita-ot/pull/4537
* need to change target branch to `release/4.4`

Jason hoping to get this into 4.4: https://github.com/dita-ot/dita-ot/pull/4735
* may be too big to get in at this point, and have a few questions

## Item 3: Doc updates and plans

Recently merged an older PR from Chris about adding a comment to SASS file for CSS. Discussion about whether that comment is good in the SASS, or if it needs to pass through to the CSS? Chris thinks good as is, just in the SASS. Re: https://github.com/dita-ot/dita-ot/pull/4631

Had discussion recently about `@importance` to mark deprecated items (parameters, extension points). Had some spec ambiguity about whether that's allowed, but Robert thinks clearly allowed. Would be small change in code to get this into our output. Can't think of any way it would cause a problem, so would like to put the change in for HTML5. Jarno will create PR for this.

## Item 4: DITA-OT Day 2026 Brussels

Coming up a week from Sunday: https://www.oxygenxml.com/events/2026/dita-ot_day.html

## Item 5: Other discussion

Text transform donation: https://github.com/dita-ot/registry/pull/169
* Two plugins, text and ascii-art
* Text plugin is a small extension to troff
* ascii-art creates human-readable tables and syntax diagrams
* Guillaume is setting up the donation, need to discuss naming. Donated as org.dita
* Project doesn't really want to adopt external plugins unless we know that we will be able to maintain them
* Some plugins say org.dita-community or similar? 
* Really several questions here -- where to host, what to name, whether it is bundled with core OT
** First one - will not plan to bundle with core dita-ot
** Could host with a repo at dita-community
** Guillaume will reach out to Eliot before donating there

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
