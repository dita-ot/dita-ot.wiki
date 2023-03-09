Attendance: a, b, c

## Item 1: Any updates about prior releases?

4.0.3 project board: https://github.com/orgs/dita-ot/projects/41

## Item 2: DITA-OT 4.1 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/36

Ops board: https://github.com/orgs/dita-ot/projects/39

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
[4142]: https://github.com/dita-ot/dita-ot/pull/4142
[4144]: https://github.com/dita-ot/dita-ot/issues/4144
