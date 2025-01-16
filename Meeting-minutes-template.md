Attendance: Robert Anderson, Radu Coravu, Jarno Elovirta, Justyna Hietala, Jason Coleman, Roger Sheen, Alex Grover, Lief Erickson, John Pashley, Amit Siddhartha, Frank Wegmann, Eric Sirois, Will MacLean

## Item 1: Any updates about prior releases?

Latest and probably last 4.2 release is 4.2.4

## Item 2: DITA-OT 4.3 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Ops board: https://github.com/orgs/dita-ot/projects/39

Not much code written over the holidays. 

Jarno working on PDF theme plugin to add support for Bookmap, with Roger doing some testing. 
* Should a theme work on a normal map *and* a bookmap?
* Should a single theme work for both bookmap with parts, and bookmap without parts?
Parts have been a big time sink on the themes, difficult to handle the cases. Hoping to give everything we need at feature level for the next release, getting theme syntax so that it works for most users. 

Have an item open for adding targets into PDF2 - think we had a pull request for it but not sure of status: https://github.com/dita-ot/dita-ot/pull/4395

Would have liked to get in support for DITA 2.0's new key replacement text ... Robert will look into the details.

## Item 3: Doc updates and plans

Talking through themes, and remaining requirements for docs. Also want to get our own theme updated and working well, which is used to highlight the things that themes can do / show off good practices for themes. The theme we started with 2 years ago worked well, but with new bookmap support we can do more. Should be able to ship something in next release. Have a few things where it's not working quite like expected - but that seems to be caused by our odd docs, which also exercise various features / edge cases.

Still discussing left-nav and whether we should restructure, how well it lines up with PDF; restructuring is likely for later. Goal with any restructuring is to try and preserve HTML file paths, as much as possible, so that old links continue to work.

Discussion of whether to continue documenting the PDF theme in MD, or use DITA. Can probably continue with MD unless we hit something that just doesn't work. Like it as an example of MD content in DITA-OT. But it also is ... really long and has a lot of reuse that would benefit from DITA. Trade-off between ideal way to write it vs using docs as example of what we can do. Also trade offs between one big page (you can control-F to find anything) and split up topics, preferences differ.

## Item 4: DITA-OT Day 2025

Next month in Copenhagen



## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
