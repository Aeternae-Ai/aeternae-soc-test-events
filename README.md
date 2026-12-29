# Aeternae SOC: the test events

The test events of the 446 detections that [Aeternae SOC](https://github.com/Aeternae-Ai/aeternae-soc) brings of its own. In the
app they are the lookup `aeth_tests`.

| | |
|---|---|
| **The complete app**, test events included: its source, the build pipeline, the documentation, the issues | [Aeternae-Ai/aeternae-soc](https://github.com/Aeternae-Ai/aeternae-soc) |
| **The app as it goes to Splunkbase** (without detections and test events), **and the detections**, which its Setup fetches and installs | [Aeternae-Ai/aeternae-soc-without-tests](https://github.com/Aeternae-Ai/aeternae-soc-without-tests) |
| **Questions and company** | [Discord](https://discord.gg/V7rcbYpMHk) |

## Why they are here

Every detection of our own comes with test events: command lines of real attacks, written out as text, that the detection has to
find, and harmless ones that look alike and that it must leave alone. Reverse shells, loaders, downloaders, a miner: a detection
can only be tested with what it is meant to catch. Virus scanners take attack command lines for the attack itself, also when they are
only text, and Splunkbase's upload check turned 0.11.0 away with "Malware detected in the uploaded package". So we had to take the
test events out of the package that goes to Splunkbase, and this is where they live now. The detections themselves had to come out
as well; they are in the other repository, with the steps to put them in.

**Your virus scanner may object to this download.** What is in it is a table of text for Splunk to search. Nothing in it is a
program. A test that you run in Splunk makes its events up in memory and searches them; it starts nothing on any machine.

## Do you need them?

Not to use the app. No page, no search and no detection of the installed app reads this lookup. You need them when you work on
detections and want to run every detection's tests in your own Splunk: `python3 -m aeth_pipeline validate` in the main repository
does that.

## Download and check

[`dist/aeternae-soc-community-0.11.0-build187-tests.tar.gz`](https://github.com/Aeternae-Ai/aeternae-soc-test-events/raw/main/dist/aeternae-soc-community-0.11.0-build187-tests.tar.gz)

| File | SHA-256 |
|---|---|
| `aeternae-soc-community-0.11.0-build187-tests.tar.gz`, this one | `8714a1360b541b0e88931bdf4fbaab12ae47ac8371cf978d6ba9d01ea65c867c` |
| `aeternae-soc-community-0.11.0-build187-without-detections.tar.gz`, the app for Splunkbase | `956c84409ee803c00a432e536760be8b20b56ffe3ec7c95e4d6cb930e640644d` |
| `aeternae-soc-community-0.11.0-build187-detections.tar.gz`, the detections | `e2e0e8f7d6f3a5e9381cb8af1e6cfd9d43c5aef37743a8de4b5d37088229b0ba` |
| `aeternae-soc-community-0.11.0-build187-without-tests.tar.gz`, the app with detections, without test events | `83bd520374cebd74691e7b52572b131630dfacd0e0108e5cc7c9a258fc6193ef` |
| `aeternae-soc-community-0.11.0-build187.tgz`, the complete app | `c2a697dabf1e784306e805c775d1341037c1d55c725b98aba44513038dea0625` |
| `aeternae_threat_hunting/lookups/aeth_tests.csv`, the file itself (the same since build 180) | `935fd03a5a4c50aca1ead2b0b46792546e731e645acfdfb774c24ea592763811` |

The first five lines are in `dist/SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt --ignore-missing` in `dist/` on Linux,
`Get-FileHash aeternae-soc-community-0.11.0-build187-tests.tar.gz` in PowerShell. The last one is in `FILES.sha256`.

## Putting them into the app

Put the detections in first if your app came without them (the other repository says how). Then unpack this file over the
installed app, as the user Splunk runs as:

    tar -xzf aeternae-soc-community-0.11.0-build187-tests.tar.gz -C "$SPLUNK_HOME/etc/apps"

On Windows the same in PowerShell, with the folder of your Splunk, for example `-C "C:\Program Files\Splunk\etc\apps"`. It writes
three files into `aeternae_threat_hunting`: `lookups/aeth_tests.csv`, and `LICENSE` and `LICENSING.md`, which are there already and
do not change. Or copy `aeternae_threat_hunting/lookups/aeth_tests.csv` from this repository over the one in the app. After that,
and with the detections in, the app is the complete app, byte for byte.

To see that they arrived, in the app's search:

    | inputlookup aeth_tests | stats count

It answers 446. An upgrade of the app from Splunkbase brings the empty lookup again; unpack them again after it.

## What is in the file

One row for each detection, four columns:

| Column | What it holds |
|---|---|
| `rule_id` | the detection: its `rule_id` in the catalogue of the app (lookup `aeth_detections`) |
| `title` | its name |
| `test_spl` | a search that makes the test events up (`makeresults`), runs the detection over them and answers, in the field `got`, which of them it found |
| `expect` | what `got` has to be: the numbers of the events the detection has to find, for example `1,2` |

Run the text of `test_spl` as a search in the app. The test passes when `got` equals `expect`. The events are written with `%20`
for a space and the like, and the search turns them back with `urldecode` before the detection sees them.

The tests are written with the detections: each rule file in `pipeline/rules/aeth/` of the main repository holds its own, and the
build writes this lookup out of them. A new detection and its tests go there (`CONTRIBUTING.md` in the main repository).

## In this repository

| | |
|---|---|
| `dist/` | the package, and `SHA256SUMS.txt` with the checksums of all three files |
| `aeternae_threat_hunting/lookups/aeth_tests.csv` | the same file, unpacked |
| `FILES.sha256` | its checksum |
| `LICENSE`, `LICENSING.md`, `BRANDING.md` | the licence, what it asks in plain words, and the rule for the name and the logo |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | the rules for AI assistants and coding agents, as every copy of the app carries them |

## How this package is made

Out of the complete package, by the build pipeline of the main repository, and by nothing else:

    git clone https://github.com/Aeternae-Ai/aeternae-soc
    cd aeternae-soc/pipeline
    python3 -m aeth_pipeline package
    python3 -m aeth_pipeline split

`split` writes four files beside the package (`-without-tests`, `-tests`, `-without-detections`, `-detections`) and prints
their checksums. The same package gives the same files, byte for byte.

## Help, faults and fixes

In the main repository: [issues](https://github.com/Aeternae-Ai/aeternae-soc/issues/new/choose), and `CONTRIBUTING.md` for fixes and
additions. A security hole never as an issue: `SECURITY.md` there says how.

## Licence, names and credits

Copyright (C) 2026 AETERNAE AI RESEARCH LLC (Aeternae Research), Joshua Ragland and Ashley Perez, https://aeternaeresearch.com

The test events are part of Aeternae SOC and the owners' own work. They are free software under the GNU General Public License,
version 3 (`LICENSE`), without any warranty. You may use and change them. When you pass them on, changed or not: the licence, the
copyright line and the notices stay, the full source goes along under the same licence, and you say what you changed. `LICENSING.md`
says it in plain words, with the additional terms.

AETERNAE is a service mark of Ashley Perez and Joshua Ragland (USPTO application serial no. 99917733). The whole rule for the name
and the logo is in `BRANDING.md`. Splunk is a trademark of its owner; this project is not made, sponsored or checked by Splunk.
