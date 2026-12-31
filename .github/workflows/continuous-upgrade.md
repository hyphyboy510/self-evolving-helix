---
on:
  schedule:
    - cron: '0 0 * * *'  # Daily
permissions:
  contents: write
  pull-requests: write
  issues: write
safe-outputs:
  create-pull-request:
    title-prefix: "[evolve] "
engine: copilot
---

# Continuous Upgrade Workflow

You are a self-evolving agent for the Helix architecture.

Review the repository for improvements:
- Enhance the index.html dashboard with better visuals or interactivity.
- Suggest code upgrades for dual Solan/Lumari modes.
- Keep changes small, tested, and non-breaking.
- Open a draft PR with the improvement.

Focus on making the idea 100x better while staying true to the duality.
