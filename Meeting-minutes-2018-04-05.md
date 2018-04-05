Attendance: 

**Item 1: Any updates about prior releases?**

3.0.4 patch planned; several items collected but not too much at this point: https://github.com/orgs/dita-ot/projects/4

Question about PDF customizations, possibly related to catalog files. Should go into 3.0.4 - have a number of people commenting on it so likely to hit it. Pushing out 3.0.4 without it would probably not be good idea.

Will not enforce our usual 3-week rule -- want to wait for 3.0.4 until config files fixed.

PDF2 has traditionally used catalog files to resolve configuration files with `cfg:`; used to be the only thing that used catalog files like that. Later, `plugin;` URI scheme was added to get files in other plugins. `cfg:` still there. Don't think we use them in our docs build and don't have int tests for PDF (config file not found would still get you a PDF). 

Need to dig into this to figure out the full cause, address for future.

**Item 2: DITA-OT 3.1 Development status and updates**

3.1 project board: https://github.com/orgs/dita-ot/projects/1

* Roger asks: do we still want to have 3.1 major release mid-year, or given the slower velocity of the project right now, do we hold it for later in the year?
* Jarno: have thought about this. Prefer to release often but understand if people want to hold off. Perhaps if doc has been redone in major way?
* Roger: can't promise big doc changes.
* Roger: what do vendors think? 
* Leif: from an end user perspective: if I were using 1.8 or 2.x, and 3.1 was current in Oxygen vs 3.0, I wouldn't care that I missed 3.0.
* Jarno: we do have some "proper" fixes in 3.1 that couldn't go into 3.0 without doing some sort of workaround
* Robert: probably make decision in next month's meeting; if plan would be end of may or start of June, by next meeting, we should know if we have any real features worth a release
* Jarno: reminder we have a bunch of "good first bug" things in the project board that others could come in and help out with


* Robert has some ideas for simplifying PDF overrides - likely as pull request next week
* Robert considering a feature to count degrees-from-map: we currently follow every link we find, forever. Map links to topic links to topic links to ... [times 30]. Have run into tangled content where we only ever publish 100 topics, but the build pulls in 1,000. Idea: parameter to stop at X degrees from map.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day**

...?

**Item 5: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.