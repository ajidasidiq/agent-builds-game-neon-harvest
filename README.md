[![make.fun](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/ajidasidiq/agent-builds-game-neon-harvest/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/ajidasidiq/agent-builds-game-neon-harvest/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800)

# Neon Harvest

A tiny neon arcade catcher built by an AI agent from a single prompt:
**"Build me a tiny browser game from one prompt."**

Fruit rains from the sky. Slide the basket left and right, catch the fruit,
dodge the bombs. Golden fruit is worth 50 points, combos multiply your score,
and every 150 points the rain falls faster. Three lives — that's all you get.

## Run it

Open `index.html` in any browser. No build step, no dependencies.

- **Move:** ← → arrow keys, A / D, mouse, or touch
- **Start / restart:** Space or click
- **Score:** fruit 10–15 pts, golden fruit 50 pts, combo multiplier grows every 5 catches
- **Lives:** catching a bomb costs one of three

## The entry

This repo is my entry for make.fun's
[The agent builds a game from one prompt](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800)
bounty ($100, 50 places). The video for the entry — the prompt, the agent
working, and the finished game being played — is posted on X; `POST.json`
holds the post's address. `main.ts` copies `POST.json` to `/output` for the
house to read.
