Attendance: Robert Anderson, Radu Coravu, John Pashley, Bob Johnson, Jarno Elovirta, Justyna Hietala, Kris Eberlein, Frank Wegmann, Roger Sheen, Peter Shepton, Jason Coleman, John Kirkilis

## Item 1: Any updates about prior releases?

DITA-OT 4.4.1 patch is out. Several minor items, nothing huge or urgent.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/59

Ops board: https://github.com/orgs/dita-ot/projects/39

Jarno has done a bunch of refactoring, largely automated. 

Jarno would like to get started on the copy-to replacement, see if it's possible to do that as originally hoped (which means doing it late in the process rather than early). Process resource IDs from the referenced topic, and then generate an equivalent `@copy-to`, which would let us reuse the same processing path between 1.x and 2.x. Had considered this change years ago and cannot remember what might have stopped it; may be easier with preprocess 2. Decent chance this means the refactor would land only in preprocess2. Robert feels strongly that we should focus on preprocess2 and not worry about making the same change in older preprocess. Robert also speculates that moving copy-to late might have messed with conref resolution with original preprocess, but if we do copy-to handling after all of the map work + at the start of the topic processing (before any conref/key resolution in the topics), it feels like it should work.

Additional discussion of MDX support; Jarno and Roger going over documentation needs in the repo wikis vs toolkit docs. Updates related to output formats may need to move from wiki to the docs. The MDX output is special in that you really have to configure it with your custom code, otherwise you end up with just plain Markdown and no special components. So likely need some examples of how to configure items -- here's how to do admonitions for system X, here is how for system Y, etc.

## Item 3: Doc updates and plans

Largely covered above with MDX discussion.

Doc site is updated for 4.4.1 with latest release notes, no other changes with that patch.

Roger has ideas of other things that might be nice to fix or change in the docs.

Banner on dita-ot.org site -- Roger working on updates to make the site banner (and a few other spots) reference the upcoming DITA-OT Day.

Update from Jarno on dita-lang.org: the site has gotten a refresh with some PR style marketing content. If you ever have updates or suggestions, come to Jarno.

Update on students who were hoping to help out - most of them are still early in the process, working out understanding Git workflows, Shane is currently helping with that process.

## Item 4: Community relations

Announcement about upcoming community relations work - Justyna Hietala will be taking on role of community manager for DITA-OT, in recognition of her really great (and really entertaining work) on engaging with the DITA-OT community. Initially this will start off with a community survey, but there are already other plans in the background.

Roger immediately nominates Justyna to also be a moderator for dita-users. A request for other jobs to add on to this plate gets no response...

## Item 5: DITA-OT Day 2027 Helsinki

Plans and discussion: https://www.oxygenxml.com/events/2027/dita-ot_day.html

We have several people we hope might contribute talks about various plugins.

Discussion leads to Jarno's idea - would be nice if we had a place where people could submit links and say "I built these docs with DITA-OT." Not for marketing or publicity, but just to know so we can see it and get an idea about how used.

## Item 6: Update on DITA 2.0 from OASIS

There is a light at the end of the tunnel? Reviews opening up to finish this off.

## Item 7: Other discussion

AI in code development for DITA-OT: John asks about whether we have documented details about our expectations? We do have an `AGENTS.md` file here now: https://github.com/dita-ot/dita-ot/blob/develop/AGENTS.md

For now the thought is that this file contains instructions for machines, while the public docs remain for humans, but this is clearly an evolving space.

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
