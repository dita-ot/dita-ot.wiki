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

Have 55 registered at the moment. All of us attending should be working on our presentations.

Justyna's question: for existing support, there are some people who have lot of DITA-OT experience, is there a way to pair up people with experience together with people who need support? Existing support channels may not get much response, and Radu cannot answer _everything_. Main issue is probably the hesitation that experts cannot commit much time to that sort of support, even if they are happy to help when available. Maybe we need a refresher on designated support paths? Current preferred place to ask questions is Github discussions, in the dita-ot organization. A lot still come in on dita-users, which has way more people following it. So questions go to both.

Eric Sirois, asking about project files: the project processing is in Java code, correct? And the part that actually copies content so you can start building underlying temp directories, is that code which is somewhat standalone that could be reused, or is it tied closely into project code? Question doesn't quite match the setup. Project code reads the project, which results in creating a list of jobs, and reads files in place - much like if you created all of those jobs as independent DITA-OT calls, at the same time. 

Jarno - when talking about new features, the `dita init` command, we have a separate repo with init projects. Has anyone any interest in looking at it, seeing if examples make any sense? 
* Discussion with background: https://github.com/orgs/dita-ot/discussions/4523
* Github repo: https://github.com/dita-ot/org.dita.init/tree/main
Do we ship that repo, with a single example? Do we expect other examples to come? We have created a foundation people can build on, what do we expect them to do with it?

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
