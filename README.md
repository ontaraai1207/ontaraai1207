# Hi, I'm Monika

I'm from India. I used to spend hours talking through startup ideas with ChatGPT. These days I use Codex to build the parts I'm curious about.

The first tool I made started with a small frustration. I kept hitting usage limits while coding, and I couldn't tell how much of my project I actually needed to share for one bug fix.

## Developer notes

- [Two ways a spreadsheet can be off by 50,000](https://ontaraai1207.github.io/context-weigh/csv-checks.html) — Try two CSV puzzles about split payments and date order.
- [One more token, six fewer files](https://ontaraai1207.github.io/context-weigh/one-token.html) — Why seven files can miss the test you’re trying to fix.
- [One PATH change, three different results](https://ontaraai1207.github.io/context-weigh/same-command.html) — Check for a missing command, a fallback and a shared target without running the tools.

[Follow via RSS](https://ontaraai1207.github.io/context-weigh/notes.xml) · [Try eight local troubleshooting examples](https://github.com/ontaraai1207/ontaraai1207/blob/main/EXAMPLES.md)

## What I'm building

**[Context Weigh](https://github.com/ontaraai1207/context-weigh)** started as a script that listed my biggest files. That was handy until the biggest file was also the one I needed. Now I can describe a task, set a token budget and see which files fit and why. [Try the 120-token challenge](https://ontaraai1207.github.io/context-weigh/try.html#challenge) in your browser and [tell me which files you’d keep](https://github.com/ontaraai1207/context-weigh/issues/8).

**[LinkProof](https://github.com/ontaraai1207/linkproof)** grew out of something easy to miss. A link can still look blue and underlined after a PDF export even if clicking it does nothing. I built a way to check the PDF against a Word document or a list of links. [Try an example](https://ontaraai1207.github.io/linkproof/) and [tell me which link you’d fix first](https://github.com/ontaraai1207/linkproof/issues/4).

**[ArtifactLens](https://github.com/ontaraai1207/artifactlens)** grew out of a developer’s report of a [deployment that failed after a successful upload](https://github.com/actions/upload-artifact/issues/614). I wanted to see exactly which files GitHub Actions would leave out. The sample shows how a tiny file inside a hidden folder can go missing. [Explore the report](https://ontaraai1207.github.io/artifactlens/demo.html) and [see if you can trace two files](https://github.com/ontaraai1207/artifactlens/issues/4).

**[AgentEnv Compare](https://github.com/ontaraai1207/agentenv-compare)** checks why a command like Git might work in your terminal and disappear inside an AI coding agent. It compares where each environment finds the command without running it. [Read a sample report](https://github.com/ontaraai1207/agentenv-compare/blob/main/DEMO.txt) or [try the beta](https://github.com/ontaraai1207/agentenv-compare/releases/tag/v0.1.0-beta.1). [What did you check next?](https://github.com/ontaraai1207/agentenv-compare/issues/1)

**[EOL Lens](https://github.com/ontaraai1207/eol-lens)** helps when a one-line edit makes the whole file look different. Compare two snapshots to see whether only CRLF and LF changed or other bytes changed too. [See a sample comparison](https://github.com/ontaraai1207/eol-lens/blob/main/DEMO.txt) or [get the beta](https://github.com/ontaraai1207/eol-lens/releases/tag/v0.1.0-beta.1).

**[RunMatrix Review](https://github.com/ontaraai1207/runmatrix-review)** checks exported GitHub Actions data against the jobs and steps you expected. [Try a successful job that skipped its tests](https://github.com/ontaraai1207/runmatrix-review#use). The review runs offline and needs no GitHub token. [Get the beta](https://github.com/ontaraai1207/runmatrix-review/releases/tag/v0.1.0-beta.1).

**[Join Lens](https://github.com/ontaraai1207/join-lens)** shows how three invoices totaling 60,000 can turn into five rows totaling 110,000 when two invoices have split payments. [Try the example](https://ontaraai1207.github.io/join-lens/) or [download the offline HTML](https://github.com/ontaraai1207/join-lens/releases/download/v0.1.0-beta.1/index.html). Your CSV files stay in your browser.

**[Date Drift](https://github.com/ontaraai1207/date-drift)** shows how a single date can move 50,000 between April and May while the overall total stays the same. [Compare both readings](https://ontaraai1207.github.io/date-drift/) or [download the offline HTML](https://github.com/ontaraai1207/date-drift/releases/download/v0.1.0-beta.1/index.html). You choose the columns. The tool never picks a date order for you.

## Want to help?

All eight tools run locally. If one earns a spot in your workflow, a star on its repository helps other developers find it. If you tried one, I'd love to hear what you expected, what happened and where you got stuck. Please use made-up filenames and links. Keep snapshots and private documents off GitHub.

### Try one task and tell me what happened

| If you’re working on… | Try this | Share one observation |
| --- | --- | --- |
| AI coding agents | [Compare one command in two environments](https://github.com/ontaraai1207/agentenv-compare#compare-two-environments) | [Did the result explain the failure?](https://github.com/ontaraai1207/agentenv-compare/issues/1) |
| A bug fix with limited context | [Choose files with 120 tokens](https://ontaraai1207.github.io/context-weigh/try.html#challenge) | [Which file would you swap?](https://github.com/ontaraai1207/context-weigh/issues/8) |
| A document going to print | [Try the example and search for `/old`](https://ontaraai1207.github.io/linkproof/) | [Which link needs attention first?](https://github.com/ontaraai1207/linkproof/issues/4) |
| A GitHub Actions release | [Find `theme.css` in Archive only](https://ontaraai1207.github.io/artifactlens/demo.html) | [Where will the stylesheet land?](https://github.com/ontaraai1207/artifactlens/issues/4) |
| A surprisingly large diff | [Compare two snapshots](https://github.com/ontaraai1207/ontaraai1207/blob/main/EXAMPLES.md#one-edit-changed-every-line) | [Which change did the comparison flag?](https://github.com/ontaraai1207/eol-lens/issues/new?title=Example%20feedback%20%E2%80%94%20Which%20change%20did%20the%20comparison%20flag%3F) |
| A CI matrix | [Check a skipped step](https://github.com/ontaraai1207/ontaraai1207/blob/main/EXAMPLES.md#a-successful-job-skipped-a-required-step) | [Which step would you require?](https://github.com/ontaraai1207/runmatrix-review/issues/new?title=Example%20feedback%20%E2%80%94%20Which%20step%20would%20you%20require%3F) |
| Spreadsheet joins | [Switch from left to inner](https://ontaraai1207.github.io/join-lens/) | [Which invoice disappears?](https://github.com/ontaraai1207/join-lens/issues/new?title=Example%20feedback%20%E2%80%94%20Which%20invoice%20disappears%3F) |
| CSV dates | [Compare April and May](https://ontaraai1207.github.io/date-drift/) | [Which total stays the same?](https://github.com/ontaraai1207/date-drift/issues/new?title=Example%20feedback%20%E2%80%94%20Which%20total%20stays%20the%20same%3F) |

### Small contributions

[Browse open starter issues](https://github.com/issues?q=user%3Aontaraai1207+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). Check the discussion for an existing volunteer before starting. If you try a demo and get stuck, a one-sentence report is welcome too.

| Interest | Try a task |
| --- | --- |
| Python | [Test two pinned files at a token limit](https://github.com/ontaraai1207/context-weigh/issues/19) · [Check staged and unstaged edits in a Git worktree](https://github.com/ontaraai1207/agentenv-compare/issues/5) |
| Browser testing | [Check Escape during text composition](https://github.com/ontaraai1207/artifactlens/issues/8) · [Try two different CSV delimiters](https://github.com/ontaraai1207/join-lens/issues/1) |
| Interface design | [Explain what a filtered report exports](https://github.com/ontaraai1207/linkproof/issues/8) · [Flag a partial monthly table](https://github.com/ontaraai1207/date-drift/issues/1) |
| Documentation | [Show how to review a two-page GitHub Actions export](https://github.com/ontaraai1207/runmatrix-review/issues/1) |

Thanks to AmiyaRabbit123 for [testing the difference between a deleted file and an omitted path in EOL Lens](https://github.com/ontaraai1207/eol-lens/pull/2). The test checks both cases in one small example.
