Attendance: Robert Anderson, Jarno Elovirta, Radu Coravu, John Pashley, Frank Wegmann, John Kirkilis, Lief Erickson, Chris Papademetrious, Patrick Wright, Roger Sheen, 

## Item 1: Any updates about prior releases?

Hotfixes from 4.0 merged into develop branch

## Item 2: DITA-OT 4.1 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/36

Jarno still looking at some features to lwdita plugin. May include in release but no promises. 

Cleaning up project board a bit, moved out tickets that are not going to make 4.1, including the desired items of removing customization dir and xsl for PDF, and cleanup of log messages.

Release branch is about ready to go, if release/4.1 branch stays open we could keep pushing to it. Jarno already has something ready for develop branch that could be cherry-picked, uses Sax property to set processing mode (strict/lax/skip) and a list of formats/extensions that should be treated as DITA. So far, list of parseable lwdita formats is a hard-coded list of extensions, this would be cleaner. 

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

Markdown work has taken a bit longer than expected - there is a lot of new stuff to document. 

Long discussion about markdown extension issues

Have some additional external input that Roger would like to incorporate, and need to finish off release notes

Probably a week's worth of work left on that; could finalize release next weekend (around June 10).

Something that probably won't be used in this release -- the markdown map; we have support for that now, but we build our docs with the (N-minus-1) version of DITA-OT, which does not have that support. Won't try to use that in the 4.1 release but can add after. 

## Item 4: Other topics

Question from Chris about moving from named templates to mode templates -- https://github.com/dita-ot/dita-ot/issues/4207

Want to keep the old named template around so that overrides don't break. We should continue to call the named template for a while - if we remove it, that needs to be documented as backwards-incompatible change. 

## Item 5: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
