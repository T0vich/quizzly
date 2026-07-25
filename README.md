<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&text=Quizzly&fontColor=ffffff&fontSize=64&fontAlignY=38&desc=Fast-paced%20trivia%20with%20a%20timer%20and%20a%20leaderboard&descAlignY=60&descSize=17&animation=fadeIn" alt="header"/>

<img src="https://skillicons.dev/icons?i=nextjs,ts,react,tailwind,vercel&theme=dark" alt="stack"/>

<br/>

<img src="https://img.shields.io/badge/state_machine-0D1117?style=for-the-badge&logo=xstate&logoColor=22D3EE" alt="state machine"/>
<img src="https://img.shields.io/badge/Open_Trivia_DB-0D1117?style=for-the-badge&logo=databricks&logoColor=8B5CF6" alt="opentdb"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&height=3&section=header" alt="divider"/>

## ⟡ &nbsp;Overview

A fast trivia game — twenty seconds per question, instant feedback, and a leaderboard that
persists between sessions. Questions come from the free Open Trivia DB.

## ⟡ &nbsp;What it does

- **`◈` Timed rounds** — a 20-second per-question timer that drives the game forward.
- **`◈` Instant feedback** — answers animate right or wrong immediately, no submit-and-wait.
- **`◈` Persistent leaderboard** — scores survive the session.
- **`◈` Category and difficulty selection** before the round starts.

## ⟡ &nbsp;Engineering notes

- **The game is an explicit state machine** — `setup → playing → results`. Timed games accumulate edge cases (timer fires as the answer lands, tab loses focus mid-question) and a machine makes those transitions enumerable instead of emergent.
- **Resilient question sourcing** — OpenTDB responses are base64-encoded and shuffled server-side, with a local fallback question bank when the API is unavailable, so the game always starts.
- **Anti-cheat is documented, not pretended.** Correct answers necessarily reach the client in a game this shape; the write-up is explicit about that boundary and what a server-authoritative version would require.

## ⟡ &nbsp;Screens

<div align="center">

<img width="90%" src="assets/question.png" alt="question"/>

<br/><br/>

<img width="45%" src="assets/leaderboard.png" alt="leaderboard"/>
<img width="45%" src="assets/landing.png" alt="landing"/>

</div>

## ⟡ &nbsp;Stack

`Next.js 16` · `TypeScript` · `React 19` · `Tailwind CSS v4` · `Motion` · `Open Trivia DB` · `Vercel`

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&height=3&section=header" alt="divider"/>

<div align="center">

> **`🔒` Source code is private.**
> This repository is a showcase card — it describes the project, not its implementation.
> Happy to give a full code walkthrough on request.

<a href="mailto:tovichxbox@gmail.com">
  <img src="https://img.shields.io/badge/Contact-0D1117?style=for-the-badge&logo=gmail&logoColor=EC4899" alt="contact"/>
</a>
<a href="https://github.com/T0vich">
  <img src="https://img.shields.io/badge/More_work-0D1117?style=for-the-badge&logo=github&logoColor=8B5CF6" alt="more work"/>
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&section=footer&reversal=true" alt="footer"/>
