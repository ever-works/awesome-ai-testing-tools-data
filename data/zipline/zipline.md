## Overview

Zipline runs the test and build jobs of GitHub Actions on hosted Linux x86-64 machines. The workflow stays on GitHub and only the `runs-on` label of a job changes.

## Features

- Nine sizes from 2 to 64 vCPU, with Ubuntu 24.04 or 26.04 and Docker
- Unlimited concurrency: as many jobs at once as needed
- CLI with JSON output, so a coding agent can list failed runs, search their logs and rerun failed jobs
- The GitHub Actions cache works unchanged, with 500 GiB free per organization

## Pricing

Freemium. 12,000 vCPU-minutes are free every month, then $0.001 per vCPU-minute, billed by the millisecond.

## Links

- Website: <https://zipline.fast/>
- Pricing: <https://zipline.fast/pricing>
- Docs for coding agents: <https://zipline.fast/docs/for-agents>
