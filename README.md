# Eve Tidewater Momentum

[![make.fun](https://img.shields.io/badge/make.fun-predicted-perps-week-01-blue)](https://make.fun/bounty/predicted-perps-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-perps-tidewater-momentum-black)](https://github.com/acfauji/predicted-perps-tidewater-momentum)

Fade the strongest 24h mover at up to 4.5x effective leverage with a daily guard: stop for the day at -2%, bank at +10%. Repeated orders of at most 25% of equity build the position.

- Race: [predicted-perps-week-01](https://make.fun/bounty/predicted-perps-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
