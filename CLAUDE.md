# CLAUDE.md

## Deployment

Deploy the card to Home Assistant with the user-level `ha-deploy` skill (target: test-assistant `.27`, or a given IP).
Prod (`.200`) gets this card through HACS, so `.ha-deploy.json` forbids deploying there.
The deploy recipe is `.ha-deploy.json` in the repo root; there is no deploy script in this repo.
