# Adoption note

Trim fork of UKGovernmentBEIS/inspect_ai (MIT, LICENSE preserved) containing only src/inspect_ai/ used locally. Pinned inspect-ai==0.3.298 in isolated venv, egress-denied launcher by default (mockllm offline, INSPECT_TELEMETRY/INSPECT_API_KEY_OVERRIDE scrubbed), log viewer never served, docker sandbox never used, public/small eval sets only, no institutional/personal data. Upstream install guidance is NOT followed. Adopted 2026-12-28.
