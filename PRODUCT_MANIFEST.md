# Product repository manifest

Built by `scripts/build_product_repo.sh` from the development repository.

Included: deterministic audit engine (`code/`), evidence connectors (SQLite
sandbox, Postgres tenant, S3-compatible bundle, SSRF-safe HTTP/JSON endpoint,
workspace bundle), closed-loop verification (`code/verification.py`), seedable
sandbox (`code/sandbox.py`), audit service with FIT verification (`service/`,
`service/forge_auth.py`), Forge app (`forge/` — issue panel with plain-language
findings, re-run verification and audit history, project-page audit queue, Rovo
agent/skill/actions/MCP with verify-remediation, workflow verification gate,
built-in incomplete/remediated workspace examples, and graph handlers/example
connector manifest), judge docs, tests, and impact metrics.

Dataset: the packaged fictional demo workspace ships as `dataset/` minus the
518-case evaluation benchmark — only the public sample set plus the
`case_533` not-applicable demo control remain, so the deployed audit service
and its tests run from this repository unchanged.

Excluded: the 518-case evaluation requests and prediction template, the
HackerRank problem statement, agent protocol/log, private premortem, scratch
and run history, tool configuration, secrets, and regression-only expectation
files (`expected_statuses.json`, vision cache). The full benchmark stays in
the development repository as a regression suite (`python3 code/main.py
--offline` must produce zero diffs against `output.csv`).
