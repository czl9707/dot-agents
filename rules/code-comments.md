# Code Comments

Default is no comment. Meaning lives in names: if code seems to need a comment, rename the function, variable, type, or file until it does not. Never write a comment explaining behavior — the code is the one authority on what happens, and a prose copy beside it drifts stale.

A comment is written only to record a design decision: why this approach was chosen over the alternatives, a non-obvious constraint that shaped the choice, or a link to the spec or issue that decided it. Everything else — restating the code, narrating the next lines, describing intent in prose — is deleted, and the code renamed or restructured so the deletion loses nothing.

Applies to inline comments, docstrings, and doc blocks alike. README files follow the same rule: sections that restate code or behavior are removed; a README keeps setup steps and recorded decisions.

Reason: a restating comment duplicates a fact that lives in two places, and only one of them compiles. The code changes, the comment stays, and the stale comment misleads. A recorded design decision does not have this failure mode: decisions are stable facts that code cannot express.
