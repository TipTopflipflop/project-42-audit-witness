# project-42-audit-witness

Public witness for the Project 42 audit chain.

This repo contains only signed audit-chain hash publications. Each file is a
JSON object recording the terminal `chain_hash`, chain length, timestamp, and
an RS256 signature over those fields produced by the Project 42 JWT private
key.

There is no research data here, no session transcripts, no participant or
researcher PII. The point of this repo is forensic: the public commit history
records what the audit chain hash was at known moments in time, so that
retroactive editing of `audit_log` rows becomes detectable by anyone.

Verification: walk `audit_log` from id=1 forward, recomputing each
`chain_hash` from the prior `chain_hash` plus canonicalised payload. The final
`chain_hash` must equal the most recent published `chain_hash` here.
