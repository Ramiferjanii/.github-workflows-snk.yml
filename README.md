# .github-workflows-snk.yml
name: Generate snake animation

on:
  schedule:
    - cron: "0 0 * * *" # every day at midnight UTC
  workflow_dispatch:

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: generate animation
        uses: Platane/snk@v3
        with:
          github_user_name: Ramiferjanii
          outputs: |
            output/pacman-contribution-graph.svg
            output/pacman-contribution-graph-dark.svg?palette=github-dark
      - name: push output
        uses: EndBug/add-and-commit@v9
        with:
          author_name: github-actions
          author_email: github-actions@github.com
          message: "chore: generate pacman contribution graph"
          add: "output/pacman-contribution-graph*.svg"
