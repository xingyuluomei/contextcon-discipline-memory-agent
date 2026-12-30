# Discipline Memory Agent – The Planner That Remembers

ContextCon Challenge 5: The Planner that remembers. Team: Xingyu Luomei.

A financial planning agent with shared memory across planner, risk auditor and reviewer roles that remembers user discipline rules across sessions and blocks violating actions such as averaging down. Synthetic data only; no real holdings or funds.

## Benchmark
20 synthetic scenarios: 10/10 violations blocked, 0 false positives; no-memory baseline 0/10. Meko cross-session memory verified separately.

## Contents
- `contextcon-submission-ready.zip` — full source package: agent.py, benchmark.py, demo.html, meko_demo.py, metrics.json, README.md, DEMO_SCRIPT.md, tests/test_agent.py, ContextCon-Discipline-Memory-Agent.pptx, ContextCon-5min-demo-script-EN.md, RECORDING_SHOT_LIST.md. Unzip and run the tests / open demo.html.
- `ContextCon-Discipline-Memory-Agent-demo-5min.mp4` — 4:52 demo video.
- `index.html` — hosted demo page (GitHub Pages).
