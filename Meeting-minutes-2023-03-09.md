Attendance: 
1. Robert Anderson, 
2. Jarno Elovirta, 
3. Roger Sheen, 
4. Radu Coravu, 
5. Lief Erickson, 
6. John Pashley, 
7. Frank Wegmann, 
8. Chris Papademetrious, 
9. Julien Lacour, 
10. Bill Gamboa
11. Josh Johnson
12. John Kirkilis
13. Stefan Jung
14. Will MacLean

## Item 1: Any updates about prior releases?

- 4.0.2 released February 18
- 4.0.3 project board: https://github.com/orgs/dita-ot/projects/41
  - Currently only contains one issue:
  - [4131] Don't log about missing target when target is external

Discussion of how to handle severity of error messages. Could we make this configurable, so users could change severity of certain messages in a plug-in, or by changing something in `configuration.properties`?

Jarno points out that each message ID indicates default severity, so could be weird if an ID suggests something is an error, but it's reconfigured to be treated as info only.

## Item 2: DITA-OT 4.1 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/36

Ops board: https://github.com/orgs/dita-ot/projects/39

Robert reports on discussions in DITA TC around syntax diagrams, exploring background of how (if?) those are still used.

Jarno working on changes in LwDITA, Saxon 12 version bump that would warrant a minor (4.1) release before the autumn. Also XSLT3 changes would be nice to use in default plug-ins. Shouldn't be a huge change for most users, but could affect anyone who has copied & modified templates from older toolkit versions, as their overrides would be harder to compare to defaults.

https://github.com/dita-ot/dita-ot/issues/4123

Could use 4.1 as an opportunity to bump other dependencies too, like FOP, etc.

LwDITA

## Item 3: Doc updates and plans

- Markdown syntax reference
  - Jarno & Roger working on revisions
  - Goal is to clarify which bits of syntax are common, 
    which specific to MDITA vs. Markdown formats
  - Up until now, maintained in wiki & copied to docs
  - Considering alternatives to simplify maintenance
  - Roger does not have permission to update plug-in wiki in Jarno's namespace
- Project files:  John unclear on difference between publication & deliverable
  - May need to clarify this further 
  - Deliverable is parent (like "Product A User Guide Draft PDF")
    - contains `context` with `id`/`input`/`profile`, `output`, & `publication`
  - Publication is effectively "type of output" (like "Draft PDF")
    - contains `transtype`, parameters, and optional additional `profile`
- Updating website JS dependencies
  - Things broke last year when updating Babel or jQuery
  - Shall we tell Dependabot to ignore those?
  - OK to bump others?
- DeltaXML working on new plug-in, add to vendor listing when ready

## Item 4: Other topics

- Locking Slack `#general` channel in favor of GitHub Discussions
- Schema support for markdown parser:  
  https://github.com/jelovirt/org.lwdita/pull/141
  - Jarno considering adding a schema reference to YAML header of Markdown topics to explicitly state how it should be parsed
  - Would be slightly more extendable than current `@format` method without needing to fork LwDITA plug-in
  - Need to make it clear how this differs from setting `@format`
    (Currently schemas only work with `@format="markdown"`)

## Item 5: Backlog discussion

Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.

Several mentioned recently:

- [4086] Go through all DITA OT information messages, 
  avoid reporting some and increase severity of others
  - Remove the `DOTJ045I` information message notifications #[2857]
  - `DOTJ031I` messages during global filtering do not consider subsequent branch filtering #[4085]
  - Fix broken key issue by raising severity of `DOTJ047I` #[3950]
	- [3950] Fix broken key issue by raising severity of DOTJ047I
- [4100] PR: Log the current deliverable when publishing DITA-OT project
  - Fixes [3948]
- [4142] PR: Support note type `other` in HTML output
- [4144] Techcomm includes still reference the non-pubid URNs

---

[2857]: https://github.com/dita-ot/dita-ot/issues/2857
[3948]: https://github.com/dita-ot/dita-ot/issues/3948
[3950]: https://github.com/dita-ot/dita-ot/issues/3950
[4085]: https://github.com/dita-ot/dita-ot/issues/4085
[4086]: https://github.com/dita-ot/dita-ot/issues/4086
[4100]: https://github.com/dita-ot/dita-ot/pull/4100
[4131]: https://github.com/dita-ot/dita-ot/pull/4131
[4142]: https://github.com/dita-ot/dita-ot/pull/4142
[4144]: https://github.com/dita-ot/dita-ot/issues/4144
