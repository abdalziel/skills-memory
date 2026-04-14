# Blackjack Strategy Trainer

**Type:** Project knowledge  
**Location:** `/Users/BlairDalziel/Documents/Claude/blackjack-strategy/`  
**GitHub:** `github.com/abdalziel/blackjack-strategy`

## What It Is
A web-based blackjack basic strategy trainer built as a single HTML file.

## Starting Locally
Double-click `Start Blackjack Trainer.command` in Finder. It:
1. Starts a `python3 -m http.server` on port **8080**
2. Waits 1 second, then auto-opens `http://localhost:8080/blackjack-trainer.html` in the default browser
3. Edit `blackjack-trainer.html` and refresh the browser — no deploy needed

**Deployment:** Hosted on Netlify. Each `git push` triggers a deploy (costs 1 Netlify credit), so test locally first.

## Key Features
- Based on "T-H Basic Blackjack" strategy by T. Hopper
- DAS (Double After Split) toggle
- NDAS pair splitting rules
- Strategy chart and drill mode

## History
- Started as `blackjack-trainer.html` at repo root
- Moved/restructured into `blackjack-strategy/` folder
- DAS toggle and NDAS rules added in a later session
- Merged via PR #1 (`abdalziel/blackjack-strategy-trainer-cSe7g`)
