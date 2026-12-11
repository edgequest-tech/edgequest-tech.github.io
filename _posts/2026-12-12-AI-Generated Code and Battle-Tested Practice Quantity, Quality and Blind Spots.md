# AI-Generated Code and Battle-Tested Practice: Quantity, Quality and Blind Spots

Dec 9, 2026 · @EdgeQuest

Writing code has become cheap. An engineer with a coding assistant can produce in an afternoon what used to take a week, and agents can open pull requests on their own. Owning code is a different matter. Every line still has to be reviewed, tested, secured, understood by the next person, and kept working for years.

The software industry spent decades learning, mostly the hard way, which practices keep that cost under control: code review, tests, well-known libraries instead of clever home-made ones, secure defaults, and boring designs that someone else has already broken and fixed. AI tools don't make those lessons obsolete. They change where the pressure falls.

This post looks at what the evidence says about AI-generated code, when sheer volume actually wins, what new kinds of failure have appeared, and the less-discussed upside: automation that catches the mistakes humans reliably miss.

## What the evidence says

The short version: AI tools really do increase output, the code they write is roughly as insecure as it was a year ago, and the cost shows up later, in maintenance and stability rather than at the keyboard.

| Source | What it measured | Finding |
| --- | --- | --- |
| [Veracode, 2026 GenAI Code Security Report](https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk) (Jul 2026) | 11 new models on 80 coding tasks, added to more than 100 models tested since 2025 | Around 44% of tasks introduced a vulnerability; the average pass rate moved from 55% to 56% |
| [GitClear, The Maintainability Gap](https://gitclear.com/the_ai_code_quality_maintainability_gap) (2026) | 623 million code changes, 2023–2026 | Heavy AI users gained about 25% velocity; duplicated code blocks rose 81%, error-masking constructs 47% |
| [Google DORA, State of AI-assisted Software Development](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) (2025) | Nearly 5,000 practitioners | AI adoption now improves delivery throughput, but still correlates with more delivery instability |
| [Sonar, State of Code Developer Survey 2027](https://www.sonarsource.com/company/press-releases/sonar-releases-2027-developer-survey-report/) (Nov 2026) | 1,026 developers and engineering managers | AI writes or significantly assists 65% of committed code; 76% generate code faster than they can verify it; only 39% say AI code is always checked before commit, down from 48% a year earlier |

Two details are worth pausing on. GitClear found that "moved" code, the usual fingerprint of refactoring, fell from 21% of changed lines in 2022 to under 4% in 2026. Teams are adding far more than they are reorganising. And GitClear's error-masking signal counts catch blocks and null-safe shortcuts that quietly swallow unexpected input. That is code that looks robust in a demo and hides the cause when it fails in production.

None of this says AI writes bad code. It says that when code is cheap to add, people add more of it, and the practices that keep a codebase coherent (refactoring, reuse, careful review) don't scale up automatically to match.

## Why battle-tested practices exist

Most engineering standards are scar tissue. Each one records an expensive failure that someone doesn't want to repeat.

- **"Don't roll your own crypto"** exists because hand-written cryptography fails in ways that tests don't catch: timing leaks, bad randomness, nonces reused once in a million calls. Libraries like libsodium or a platform's standard crypto API carry years of attacks and fixes.
- **Parameterised queries** exist because string-built SQL kept getting injected for two decades.
- **Code review** exists because the author is the worst person to spot their own assumptions.
- **Tests in CI** exist because "it worked on my machine" was never true for long.
- **Boring, well-known designs** exist because someone else has already found their edge cases.

The common thread is that these practices move knowledge out of individual heads and into shared, reusable form. A senior engineer follows them partly from understanding and partly from habit, and the habit matters: it works on a bad day.

A language model has absorbed a lot of that knowledge, but unevenly. It has seen the secure pattern and the insecure one, often in similar numbers, and it reproduces whatever fits the prompt. It knows the standard, but it doesn't reliably follow it unless something forces it to. In practice that means the surrounding process has to supply the discipline: the linter, the test suite, the reviewer, the security scanner and the dependency policy.

## When quantity beats quality, and when it doesn't

Volume is not always the enemy. Sometimes producing ten rough options quickly is worth more than one careful one. Two questions decide which situation you are in: how long will this code live, and what does it cost if it's wrong?

**Quantity wins** when code is short-lived or cheap to be wrong about: prototypes, spikes to test an idea, throwaway scripts, internal dashboards, test scaffolding, data migrations you'll run once and check by hand. Here, speed buys learning, and a rough answer today beats a polished one next week.

**Quality wins** when code is long-lived and expensive to get wrong: authentication, payments, cryptography, consensus logic, anything handling personal data, public APIs that others will build on, and infrastructure code that runs with high privileges. Here, every extra line is a liability that someone has to understand in three years.

&#91;embedded content: Where AI-generated volume pays off · lifespan × cost of failure\]

The further up and to the right a piece of code sits, the more the old practices matter, whoever or whatever wrote it.

The trap is the middle: code that started as a prototype and quietly became production. AI deepens this trap because the prototype arrives looking finished, with tidy names, comments, and even tests.

There is a second-order effect too. When generation is cheap, the bottleneck moves to review. A team that can produce three times as many pull requests doesn't get three times as many reviewers, so review becomes shallower, and shallow review is exactly where the 44% vulnerability rate gets through. The curl project saw the same dynamic from the outside: a flood of AI-generated bug reports pushed it to end its bug bounty in January 2026, because the cost of reading low-quality submissions had become higher than the value of the good ones.

## New failure modes

Some problems with AI-generated code are old problems at higher volume. Others didn't exist before.

**Hallucinated dependencies ("slopsquatting").** Models sometimes import packages that don't exist, and they tend to invent the *same* fake names again and again. In [Spracklen et al., USENIX Security 2025](https://arxiv.org/abs/2406.10279), researchers generated 576,000 code samples with 16 models. They found that 5.2% of packages suggested by commercial models and 21.7% from open-source models didn't exist, and 43% of hallucinated names came back in all ten repeated runs of the same prompt. That predictability is what makes it exploitable: an attacker registers the invented name on npm or PyPI and waits for someone, or some agent, to install it. A [2026 replication by Aleksandr Churilov](https://www.alphaxiv.org/abs/2605.17062) on five current frontier models found lower and much more similar rates (4.6% to 6.1%), but also 127 fake package names that all five models invented identically, so one malicious registration could catch users of every vendor.

**Insecure defaults that look fine.** The typical AI security bug isn't exotic. It's a missing authorization check, a permissive CORS setting, a secret in a config file, or input passed straight into a query. These are exactly the mistakes that old standards were written to stop, now produced faster and with confident comments.

**Agents with too much access.** A coding agent that can run shell commands, install packages and push commits has the privileges of the developer who launched it. That makes it a target. Researchers have shown agents being steered by prompt injection hidden in ordinary-looking content such as READMEs, code comments and issues; the [AIShellJack framework](https://arxiv.org/abs/2605.25871) tested 314 injection payloads against popular coding assistants. It has already happened for real. In the [Clinejection incident](https://labs.cloudsecurityalliance.org/research/csa-research-note-clinejection-prompt-injection-cicd-cache-p/) on 17 February 2026, an attacker put instructions in the title of a GitHub issue on the Cline repository. The project's AI triage bot read the title as a command, which led to stolen npm publishing tokens and a malicious `cline@2.3.0` release that stayed up for about eight hours. The agent isn't malicious; it just can't reliably tell the developer's instructions apart from an attacker's text in the same input.

**No paper trail.** When an agent fetches and runs whatever a doc suggests, there may be no build artifact or commit to audit afterward. Traditional supply chain controls assume a human made a choice that left a record.

## When automation breaks human blind spots

The same technology that produces careless code at scale is also very good at finding the bugs humans have walked past for years.

Human reviewers have predictable blind spots. We read code in the order it's written, not the order it runs. We trust code that has been in production a long time. We skim the boring parts, such as error paths, length checks and integer conversions, which is exactly where memory-safety bugs live. And we stop looking once a change "seems fine".

Automated analysis doesn't get bored. Anthropic's Project Glasswing, which started in April 2026, used a restricted model to scan open-source software for vulnerabilities. By October, Claude models had flagged 29,439 candidate vulnerabilities in open-source code; external security firms reviewed 6,123 of them and confirmed 92.7% as real. Some sat in mature, widely used projects, including a critical flaw in the wolfSSL TLS library.

That result has an uncomfortable second half. Finding bugs is now faster than fixing them. Of the first 1,596 findings disclosed to maintainers, only 97 had been patched by late May. The bottleneck has moved from discovery to the small number of people able to write and ship a correct fix, which is the review bottleneck again, seen from the other side.

Automation also creates a blind spot: automation bias. When a tool usually gets things right, people stop checking. Green CI, a passing security scan or a confident AI explanation all invite a reviewer to approve without reading. In a Stanford user study, [Perry et al., ACM CCS 2023](https://arxiv.org/abs/2211.03622), 47 participants solved security-related programming tasks with or without an AI assistant. Those with the assistant wrote insecure solutions more often on four of the five tasks, and were more likely to believe their code was secure. The tool caught some errors and, at the same time, lowered the guard against the ones it missed.

So automation breaks human blind spots only when it is set up to challenge people, not reassure them. A scanner that blocks a merge until someone explains a finding works. A dashboard that shows "all green" and is never questioned does not.

## A workable stance

The answer isn't to ban AI tools or to trust them. It's to make the old practices load-bearing again, and to point automation at the places where humans are weakest.

1. **Match the rigor to the risk.** Decide up front which parts of the codebase are "quantity" zones and which are "quality" zones. Let AI move fast in prototypes and tooling; require design review, a second reviewer and security sign-off for authentication, crypto, payments and anything privileged.
2. **Keep the standards in the toolchain, not in people's memory.** Linters, static analysis, secret scanning, dependency allow-lists and required tests apply equally to code written by people and by models, and they don't get tired.
3. **Treat every new dependency as a decision.** Before adding it, check that a package exists, who maintains it, and how old it is. Use lockfiles and hashes. This catches slopsquatting and ordinary supply chain attacks alike.
4. **Limit what agents can touch.** Run coding agents with scoped credentials, in sandboxes where possible, without push access to protected branches, and with network and install permissions as narrow as you would give a new contractor.
5. **Keep changes reviewable.** Keep pull requests small, describe intent clearly, and make the person who submits AI-written code accountable for understanding it. "The model wrote it" is not an explanation.
6. **Budget for refactoring.** If AI increases output by a quarter, spend some of that gain removing duplication and consolidating code, or maintenance costs will arrive later with interest.
7. **Use AI to review, not just to write.** Point models at the boring, high-risk paths humans skim, and treat their findings as questions that someone must answer, not as a green tick.

The industry's best practices were never about who types the code. They were about making sure that what ships has been understood, checked and designed to fail safely. That job hasn't changed. There is just a lot more code to do it for.

## Postscript: cracks in the battle-tested code

This post leans on "battle-tested" as if it meant "correct". It doesn't, and 2026 made that hard to ignore. Some of the most reviewed security code on the internet turned out to have bugs that AI analysis found and people had walked past for years.

- **OpenSSL.** The [January 2026 security release](https://aisle.com/blog/aisle-discovered-12-out-of-12-openssl-vulnerabilities) fixed twelve new vulnerabilities, including a high-severity stack buffer overflow, and AISLE's AI system found all twelve. Some had been in the code for decades; the affected versions reach back to 1.0.2. For five of them, the fix that shipped was the one the AI proposed. AISLE then [found five of the seven](https://aisle.com/blog/aisle-discovers-20-openssl-zero-days-in-6-months) fixed in the April release.
- **wolfSSL.** [CVE-2026-5194](https://red.anthropic.com/2026/cvd/findings/ANT-2026-7DG11TPA), rated critical, came from missing digest-size checks in ECDSA verification, which let forged certificates pass as valid. It was found with Claude Mythos Preview. wolfSSL runs in routers, IoT devices and embedded systems, the kind of hardware that rarely gets updated.
- **SQLite.** Google's Big Sleep agent [found an exploitable memory-safety bug](https://projectzero.google/2024/10/from-naptime-to-big-sleep.html) in 2024 in a codebase that had been fuzzed many times. It was fixed the same day, before it reached a release.

None of these bugs survived because the maintainers were careless. They survived because reviewers are people. Checking the four-hundredth length field in a certificate parser late on a Friday is tedious, and everyone wants to go home. Teams are small, attention runs out, and "this has worked for fifteen years" starts to feel like proof when it is only evidence. "Battle-tested" really means the code survived the attacks people tried, not every attack that is possible.

A model doesn't get bored at the four-hundredth check, and it doesn't assume old code is safe. That is the real case for pointing AI at the foundations.

This doesn't turn the argument of the post upside down. The fixes went into the same libraries, and the right response is still to use OpenSSL and keep it updated, not to write your own TLS. What changes is the meaning of "tested": it is something you keep doing, not a badge a library earned once. And the human bottleneck hasn't gone away. It has moved from finding the bugs to fixing them.

## Sources

- [Veracode: 2026 GenAI Code Security Report](https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk)
- [GitClear: The Maintainability Gap, AI code quality in 2026](https://gitclear.com/the_ai_code_quality_maintainability_gap)
- [The New Stack: Your AI coding spend bought 25% more output, duplication rose 81%](https://thenewstack.io/ai-coding-duplication-rose/)
- [Google Cloud: Announcing the 2025 DORA report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- [Sonar: 2027 State of Code Developer Survey report](https://www.sonarsource.com/company/press-releases/sonar-releases-2027-developer-survey-report/)
- [Spracklen et al.: We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs (USENIX Security 2025)](https://arxiv.org/abs/2406.10279)
- [Churilov: The Range Shrinks, the Threat Remains, re-evaluating LLM package hallucinations on the 2026 frontier-model cohort](https://www.alphaxiv.org/abs/2605.17062)
- [AIShellJack: prompt injection attacks against AI coding assistants](https://arxiv.org/abs/2605.25871)
- [Cloud Security Alliance: Clinejection, prompt injection in GitHub issue titles](https://labs.cloudsecurityalliance.org/research/csa-research-note-clinejection-prompt-injection-cicd-cache-p/)
- [Schneier on Security: AI coding agents are installing untrusted code on corporate networks](https://schneier.com/blog/archives/2026/09/ai-coding-agents-are-installing-unknown-untrusted-code-on-corporate-networks.html)
- [SIG: Mythos and Project Glasswing explained, October 2026 update](https://www.softwareimprovementgroup.com/blog/mythos-project-glasswing-security/)
- [Cloud Security Alliance: Project Glasswing, AI discovery outpaces open source patching](https://cloudsecurityalliance.org/artifacts/project-glasswing-ai-discovery-outpaces-open-source-patching-capacity)
- [Perry et al.: Do Users Write More Insecure Code with AI Assistants? (ACM CCS 2023)](https://arxiv.org/abs/2211.03622)
- [LWN: Open source security in spite of AI (curl at FOSDEM 2026)](https://lwn.net/Articles/1058266/)

* [AISLE: AISLE discovered 12 out of 12 OpenSSL vulnerabilities](https://aisle.com/blog/aisle-discovered-12-out-of-12-openssl-vulnerabilities)
* [AISLE: 20 OpenSSL zero-days in 6 months](https://aisle.com/blog/aisle-discovers-20-openssl-zero-days-in-6-months)
* [Anthropic: ANT-2026-7DG11TPA, wolfSSL CVE-2026-5194](https://red.anthropic.com/2026/cvd/findings/ANT-2026-7DG11TPA)
* [oss-security: wolfSSL 5.9.1 CVE fixes](https://openwall.com/lists/oss-security/2026/04/14/6)
* [Google Project Zero: From Naptime to Big Sleep](https://projectzero.google/2024/10/from-naptime-to-big-sleep.html)
