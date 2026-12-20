# SnowSwap — Secret Santa, sorted in a minute

**Winter Hacks (WeMakeDevs × AWS Builder Center) submission draft**
Solo project by Vikas Jhade — final-year B.Tech Information Technology, MITS Gwalior (2027).

## The problem (simple version)
Every December, friend groups, hostels and office teams want to do Secret Santa — then spend an hour in a group chat arguing about who gifts whom, someone draws their own name, and the "secret" leaks. SnowSwap fixes that in one flow.

## What it does
1. Create a group: name, gift budget (₹), reveal date.
2. Add people with an optional wishlist hint.
3. Hit **Shuffle** — the app computes a **derangement** (a random matching where nobody is assigned to themselves) and gives each person a private reveal code.
4. Each person enters only their own code to see who they are gifting and that person's wishlist hint. The organiser never has to reveal the full list.

## How it works (so I can explain it in an interview)
- **Derangement algorithm:** Fisher–Yates shuffle, repeated until no index maps to itself, with a rotation fallback so it always terminates. Verified: no self-matches and all receivers unique across thousands of runs for group sizes 3–30.
- **Privacy by codes:** matches are not shown as a public list; each giver gets a random 6-character code and reveals only their own match.
- **State:** demo build keeps data in `localStorage`, so it works with zero setup and no sign-up.
- **Stack:** HTML/CSS/JavaScript in one file for the hackathon demo (my core stack is React/Next.js/TypeScript/Node.js — this is intentionally the smallest honest version that works end-to-end tonight).

## AWS plan (honest status)
- **Tonight's demo:** static site live at https://vikas0k.github.io/snowswap/ ; AWS Amplify deploy requires a full AWS account (Builder ID alone is not enough), so Amplify/DynamoDB is the documented next step, not claimed as deployed.
- **Next step after the hackathon:** move group/match storage to **Amazon DynamoDB** behind **API Gateway + Lambda**, so codes can be shared as links across devices instead of one browser. I am new to AWS and did the student verification for this event today; I am not claiming the DynamoDB backend is built yet.

## Run it
Open `index.html` in any browser. Add 3+ people → Shuffle → reveal with a code.

## Demo video script (<3 minutes)
- 0:00 "Hi, I'm Vikas, final-year B.Tech IT. Every Secret Santa starts with group-chat chaos — SnowSwap ends it in a minute."
- 0:20 Create group "Hostel Block C", budget ₹500, add 4 friends with wishlist hints.
- 0:50 Hit Shuffle. "Behind this is a derangement — nobody can draw themselves, and every receiver is unique."
- 1:20 Copy one person's code, reveal: "Only I see my match and their hint. The organiser doesn't leak the list."
- 1:50 "Demo is live on GitHub Pages; AWS Amplify + DynamoDB + Lambda is next so codes work across phones."
- 2:20 "SnowSwap — one winter problem, one working flow. Thank you."

## Tonight's checklist (deadline midnight IST, Sun 20 Dec 2026)
- [ ] Vicky approves idea/name (or swaps in his own)
- [ ] Push this folder to a new GitHub repo under his account (he does the push/login; first significant repo)
- [ ] Deploy `index.html` to AWS Amplify (or S3 static hosting) and paste live URL in writeup
- [ ] Record demo video from script above
- [ ] Submit on WeMakeDevs: repo link + writeup + video, before midnight with buffer
