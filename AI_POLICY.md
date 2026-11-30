# AI Contribution Policy

Last reviewed: 2026-11-30

Most code in Hive Commons repositories is written by AI agents, and AI help
is welcome. This policy says how to use it so maintainers can trust what they
review. It applies alongside [CONTRIBUTING.md](CONTRIBUTING.md),
[GOVERNANCE.md](GOVERNANCE.md) and [SECURITY.md](SECURITY.md).

This policy is not legal advice. For the legal background, read the Linux
Foundation's
[Guidance Regarding Use of Generative AI Tools for Open Source Software Development](https://www.linuxfoundation.org/legal/generative-ai).
CNCF has no separate foundation-wide AI policy at the time of writing, and it
defers to the LF guidance
([cncf/foundation#1285](https://github.com/cncf/foundation/issues/1285)).

## 1. Scope

This policy covers every repository in the `hivecommons` organization: code,
tests, docs, commit messages, PR descriptions, issues, reviews and security
reports, from people or hive agents, made with any AI tool. Using AI only to
read, search or learn, with none of its output in your contribution, is out
of scope.

## 2. What is allowed

You may use AI tools to write, review, test, translate or explain any
contribution, as long as you follow the rules below. We do not require any
particular tool or vendor. Check that your tool's terms of use do not limit
how its output can be used in a way that conflicts with our license. The LF
guidance asks contributors to check this.

## 3. Disclosure

Disclose AI help whenever a tool wrote or substantially changed part of your
contribution. You do not need to disclose spell-checking, search, or
completions of a few words.

- **Commit trailer.** Add one `Assisted-by:` line per tool to each commit
  that the tool helped write:

  ```text
  Assisted-by: AGENT:MODEL [TOOL ...]
  Assisted-by: claude-code:claude-opus-5-5
  ```

  The LF report recommends this format, which the Linux kernel introduced.
  The kernel has since moved disclosure to the patch cover letter
  ([commit 1e035297ffda](https://git.kernel.org/torvalds/c/1e035297ffda)).
  We keep the trailer because it is machine-readable, and also ask for the
  PR note below.
- **PR description.** Add a sentence saying which tool you used, what you used
  it for, and how you checked the result.
- **`Co-authored-by` is for people.** Use it to credit a human who
  contributed, for example the author of the issue that a PR fixes. Name
  tools and models in `Assisted-by` instead. Some tools add a model
  `Co-authored-by` line by default. We tolerate that line, but it does not
  replace `Assisted-by`.
- **Hive agents disclose by default.** Agent PRs are opened by the hive
  GitHub App, so the author is visibly a bot, and agent commits name the
  agent role (for example `scanner`) in their sign-off. Where an operator
  has turned on the hive's `Assisted-by` commit setting (off by default),
  agent commits also carry `Assisted-by: AGENT:MODEL`.

## 4. Human responsibility

A person is accountable for every contribution.

- **If you submit it, you own it.** Review all AI output line by line before
  you open a PR. You must be able to explain every change and answer review
  questions yourself. Do not leave the first review of AI output to the
  maintainers.
- **Agents are tooling, not members.** Each hive agent has a responsible
  maintainer who operates it and answers for its output (see
  [GOVERNANCE.md](GOVERNANCE.md)).
- **Agent work goes through gates.** Agent PRs pass the same required CI
  checks as human PRs. The repository's ACMM level (section 10) decides
  whether a human must release a `hold` before merge, or whether eligible
  PRs may merge on green CI. Merge-on-green never skips a red required
  check, a DCO failure or a human-applied `hold`. The maintainer who enabled
  auto-merge for a repository is accountable for what it merges.

## 5. DCO and sign-off

Every commit needs a [Developer Certificate of Origin](https://developercertificate.org)
sign-off (`git commit -s`), as described in [CONTRIBUTING.md](CONTRIBUTING.md).

- **Sign only your own commits.** A person never adds `Signed-off-by` for
  anyone else, whether another person, an agent or a tool. An AI tool working
  for you must not add a sign-off itself. You add yours after you review its
  work.
- **Hive agents sign only their own commits.** An agent signs off the commits
  it authored, under its own agent identity on the GitHub App's address. It
  never signs for a person, including the issue author it credits with
  `Co-authored-by`.
- **No bypasses.** Maintainers do not merge over a failing DCO check.

## 6. Licensing and copyright

- Contributions are accepted under the repository's license, Apache-2.0 unless
  that repository says otherwise. Everything you submit must be compatible
  with it.
- Do not submit output that reproduces third-party code or text unless you
  have the right to contribute it, you keep its copyright and license notices,
  and its license is compatible with Apache-2.0. If you cannot tell where
  output came from and it looks copied, leave it out. Some tools can filter or
  flag output that matches public code. The LF guidance suggests using them.
- Whether purely AI-generated material can be protected by copyright is
  unsettled and varies by country. In several jurisdictions, work made
  entirely by AI without human creative input is not protected. Copied
  material keeps its original copyright. None of this changes what you
  certify under the DCO.

## 7. Security reports

AI-assisted vulnerability reports are welcome, because good reports protect
users. Before you file one:

- reproduce the issue yourself on a supported version, and confirm that every
  file, function and line the report names actually exists;
- remove speculation, and say clearly what you could not verify;
- disclose AI use in the report;
- report privately as described in [SECURITY.md](SECURITY.md), never in a
  public issue.

Hive agents meet the same bar. Unverified or invented reports are closed, and
repeat senders may be blocked.

## 8. Quality expectations

- Keep PRs small and focused, and link an issue (`Fixes #N`).
- Follow the test policy in each repository's CONTRIBUTING.md. A behavior
  change needs a test that fails without it.
- Describe only what you actually did. Never claim tests or checks you did
  not run.
- Do not open bulk, unrequested changes (mass reformatting, repo-wide
  rewrites, generated "cleanups") without an accepted issue.
- Search open issues and PRs first so you do not duplicate work in progress.

## 9. How maintainers handle non-compliant PRs

- **Missing disclosure or sign-off:** we ask you to fix it. The PR waits until
  you do.
- **Low effort or cannot be explained:** we may close it with a link to this
  policy and no detailed review. You may reopen it once it meets the bar.
- **Fabricated content** (invented test results, APIs or vulnerabilities):
  we close it, and repeated cases go through the
  [Code of Conduct](CODE_OF_CONDUCT.md) process.
- **Agent PRs:** a maintainer may close the PR, add `hold`, pause the agent, or
  lower the hive's ACMM level. The agent's responsible maintainer follows up.

## 10. ACMM levels and agent permissions

Hive sets agent autonomy with the six levels of the AI Codebase Maturity
Model (ACMM) ([paper](https://arxiv.org/abs/2604.09388),
[policy matrix](https://github.com/hivecommons/hive/blob/v5/src/docs/acmm-policy-matrix.md)).
Raising a level is always a human decision.

| Level | Agents may | Who merges |
| --- | --- | --- |
| L1 Assisted | Advise inside the hive only. No GitHub writes. | Humans |
| L2 Advisory | Report findings. The reviewer agent posts comment-only reviews. | Humans |
| L3 Quality-gated | The quality agent opens PRs, each labelled `hold`. | A human releases `hold`, then merges |
| L4 Security-aware | File issues. Quality, security and CI agents open `hold` PRs. | A human releases `hold`, then merges |
| L5 Semi-autonomous | Open issues and PRs in every lane. Every agent PR gets `hold`. | A human releases `hold`, then merges |
| L6 Autonomous | Eligible PRs merge on green CI, with auto-merge set per repository. PRs to repos outside the hive stay held. | Automation, under the gates in section 4 |

At every level, agent reviews are advisory and never count as a required
human approval.

## 11. Reviewing this policy

The maintainers review this policy every six months. They also review it
when the LF or CNCF publishes new AI guidance, or when attribution practice
changes across the ecosystem. Changes are made by pull request under the
lazy-consensus rule in [GOVERNANCE.md](GOVERNANCE.md). A reusable version for
other projects is in the
[Hive docs](https://github.com/hivecommons/hive/blob/v5/src/docs/ai-contribution-policy.md).
