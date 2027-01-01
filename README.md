# P1Kit

**Drop anything from an incident.** A prod log, a JWT, a cron expression, a CIDR
block, a Kubernetes manifest — P1Kit figures out what it is and opens the right
tool, without uploading it anywhere.

**Live:** https://agentbantu-wq.github.io/p1kit/

30 free SRE tools in one HTML file. No sign-up, no server, no uploads — every
tool runs in your browser, so it is safe for production data. Save the page and
it works offline.

## Tools

**Incident** — Log scrubber (redact secrets/PII before sharing) · Incident
timeline → postmortem Markdown · SLO & error budget · Burn-rate alerts ·
Availability nines · Latency percentiles · MTTR/MTBF

**Kubernetes** — CPU/memory units · Secret YAML generator · Deployment YAML
generator · Cron explainer with next runs

**Network** — CIDR calculator · HTTP status lookup · Port lookup · DNS record
explainer

**Developer** — JSON formatter · JWT decoder · Base64 · URL parse · Regex
tester · Diff checker · Hash generator · UUID v4/v7 · Secret generator ·
Timestamp converter

**Systems** — chmod calculator · Retry backoff · Little's Law · Bandwidth &
transfer time · PromQL starter queries

## Why

Most "free online tools" ask you to paste production logs, tokens and customer
data into a stranger's server. P1Kit doesn't have a server. Open devtools, watch
the network panel — it stays empty.

## Run it yourself

Open `index.html`, or host it anywhere static. Fork it and put it inside your
own network if you like.

## Request a tool

Open an issue with the tool you reach for during incidents. That is how the
list grows.

Built by Shiva Sampathi ([@OncallP1](https://x.com/OncallP1)). MIT licensed.

## Citation

If you use P1Kit in your work, please cite it via the
[`CITATION.cff`](CITATION.cff) file in this repository, or GitHub's
"Cite this repository" button. Author: Shiva Sampathi.

## Related tools

Part of an open-source SRE toolset by the same author:

- [postmortem-copilot](https://github.com/agentbantu-wq/postmortem-copilot) — incident timelines to blameless postmortem drafts
- [k8s-timeline](https://github.com/agentbantu-wq/k8s-timeline) — Kubernetes incident timeline reconstructor
- [sentinel](https://github.com/agentbantu-wq/sentinel) — AI-native on-call and incident response platform with deterministic paging
- [alertnoise](https://github.com/agentbantu-wq/alertnoise) — audits alert history for noisy, flapping, non-actionable pages

## License

MIT — see [LICENSE](LICENSE).
