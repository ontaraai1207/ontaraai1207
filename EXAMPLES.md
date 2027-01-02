# Eight checks you can repeat locally

Pick the symptom closest to yours. Each example gives you a result to compare with your own. Please keep private projects, file paths, snapshots and documents off public threads.

## A command works in my terminal but fails in my coding agent

[AgentEnv Compare](https://github.com/ontaraai1207/agentenv-compare) · [Sample output](https://github.com/ontaraai1207/agentenv-compare/blob/main/DEMO.txt)

A tool can disappear entirely, or a global installation can quietly take its place. Check a project-specific command alongside one installed globally. Use Python 3.12+ and a fresh output filename for each capture.

```sh
# Your terminal
python3 agentenv.py capture --role human --out terminal.snapshot.json --tools hello gh
# The agent's own terminal
python3 agentenv.py capture --role agent --out agent.snapshot.json --tools hello gh
# Back in your terminal
python3 agentenv.py compare terminal.snapshot.json agent.snapshot.json
```

With two temporary directories on Linux, removing the project directory from the agent's search path produced `missing_in_agent` for hello and `different_path` for gh. This simulates the lookup symptoms. If both environments use the same shim, check versions separately.

[Which status did you see, and what did you try next?](https://github.com/ontaraai1207/agentenv-compare/issues/1)

## The PDF looks right but the links are gone

[LinkProof](https://github.com/ontaraai1207/linkproof) · [Try the built-in example](https://ontaraai1207.github.io/linkproof/)

Make three shapes that all link to the same URL. Export a PDF, choose the URL list input and paste that address on three separate lines. Checking a unique URL just once would miss a partial failure.

The [public PowerPoint example](https://github.com/OfficeDev/office-js/issues/6567) has three references to the same destination on slide one. With that three-line checklist, LinkProof found **3 of 3** in the attached Windows PDF and **0 of 3** in the attached Mac PDF. Poppler's `pdfinfo -url` returned the same counts. These results describe the attached files only. A matching count still leaves placement to check manually.

[Report a difference with fictional links and your export method](https://github.com/ontaraai1207/linkproof/issues/new?template=feedback.yml)

## My upload succeeded but the download has the wrong folder layout

[ArtifactLens](https://github.com/ontaraai1207/artifactlens) · [Search the sample archive](https://ontaraai1207.github.io/artifactlens/demo.html)

Suppose the next job needs `root/relative/path/to/my/file.js`. Here is what the local preview predicted for two upload-artifact v7 inputs using the same fictional files.

| Upload path | Archive member | Strict check |
| --- | --- | --- |
| `root/relative/path/to/my/file*` | `file.js` | Exit 1 |
| `stage/` with the full tree copied underneath | `root/relative/path/to/my/file.js` | Exit 0 |

After the build, run the CLI from your workspace with the exact path the next job expects. Substitute your own workflow and CLI locations.

```sh
node /path/to/artifactlens/cli.js preview .github/workflows/release.yml --strict --require root/relative/path/to/my/file.js
```

[Did your downloaded archive differ from the preview?](https://github.com/ontaraai1207/artifactlens/issues/new?template=bug.yml)

## The best match is too large for my token budget

[Context Weigh](https://github.com/ontaraai1207/context-weigh) · [Try the 120-token challenge](https://ontaraai1207.github.io/context-weigh/try.html#challenge)

For a small, reproducible check, run this in a **fresh empty directory** with Git and the Context Weigh CLI installed. The example uses a POSIX shell.

```sh
git init -q
python3 - <<'PY'
from pathlib import Path
Path("login.py").write_bytes(b"def login():\n    pass\n" + b"# note\n" * 200)
Path("test_login.py").write_bytes(b"def test_login():\n    pass\n")
PY
git add login.py test_login.py
context-weigh select login --budget 7
```

With the default byte estimate, the implementation costs 356 tokens and the test costs 7. A budget of 6 selected nothing, 7 selected the test alone and 363 selected both. A shortlist can still miss the code needed for the fix. Review it before sharing.

[Which file did you expect to see?](https://github.com/ontaraai1207/context-weigh/issues/new?template=selection.yml)

## One edit changed every line

[EOL Lens](https://github.com/ontaraai1207/eol-lens) · Run in a fresh copy of the repository with Python 3.10 or newer. Use a directory where `demo.txt`, `before.json` and `after.json` do not exist.

```sh
python -c 'from pathlib import Path;Path("demo.txt").write_bytes(b"a\r\n")'
python eol_lens.py capture --root . --out before.json demo.txt
python -c 'from pathlib import Path;Path("demo.txt").write_bytes(b"a\n")'
python eol_lens.py capture --root . --out after.json demo.txt
python eol_lens.py compare before.json after.json --check
```

In a POSIX shell or PowerShell, expect `crlf_lf_only` and exit code 1. Repeat with fresh snapshots and change the second line of sample data to `b"b\n"` to see `other_byte_changes`.

## A successful job skipped a required step

[RunMatrix Review](https://github.com/ontaraai1207/runmatrix-review) · Run from the project root with Python 3.10 or newer.

```sh
python runmatrix.py --run examples/run.json --jobs examples/jobs-skipped.json --expect examples/expected.json --require-attempt
```

Expect `REVIEW BLOCKED` and exit code 1. The synthetic job succeeded but its required `Run tests` step was skipped. Substitute `examples/jobs.json` to see a match. Inspect real test logs separately.

## My invoice total grew after a join

[Open Join Lens](https://ontaraai1207.github.io/join-lens/) with its built-in example. No files are required.

1. In the left join, three invoices become five rows. The original 60,000 becomes 110,000 because two invoices each match two payments.
2. Choose **Inner join** and click **Analyze impact**. The total falls to 100,000 across four rows. The unmatched 10,000 invoice disappears, but the repeated amounts remain.
3. Select **Show local matching key values** to see which two invoices repeat. Use only the example when sharing results.

[Download the standalone HTML](https://github.com/ontaraai1207/join-lens/releases/download/v0.1.0-beta.1/index.html) to run offline.

## The annual total matches but the monthly reports disagree

[Open Date Drift](https://ontaraai1207.github.io/date-drift/) with its built-in example. You can also [download the standalone HTML](https://github.com/ontaraai1207/date-drift/releases/download/v0.1.0-beta.1/index.html) and open it offline.

1. Find the input total of 80,000 and the one ambiguous record.
2. Compare April across the two columns. The day-first total is 10,000 and the month-first total is 60,000. May changes by the same amount in the opposite direction.
3. Select **Show source date text**. The 50,000 entry reads `04/05/2027`. It could mean 4 May or 5 April. Check the source before choosing either interpretation.
