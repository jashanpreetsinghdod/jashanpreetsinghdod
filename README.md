<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/skyline-still.svg"><img src="./assets/skyline.svg" width="100%" alt="Jashan Dod · Backend engineering and applied AI · IIIT Una CSE ’27"></picture>
</p>

<p align="center">
  <a href="https://leetcode.com/u/forearmssss/"><img src="./assets/leetcode.svg" height="30" alt="LeetCode"></a>
  <a href="https://github.com/elastic/kibana/pull/313264"><img src="./assets/elastic.svg" height="30" alt="Kibana PR"></a>
  <a href="https://github.com/jashanpreetsinghdod?tab=repositories"><img src="./assets/github.svg" height="30" alt="Repositories"></a>
</p>

I'm **Jashan**, a final-year CS student at **IIIT Una**. I build backend services and AI tools. My favorite bugs are the ones that only show up when two requests arrive at the same time.

- **ModelSuite.ai** · Worked on real-time chat and workspace collaboration as a full-stack intern.
- **Mridang ’26** · Led the backend team for our college festival, from event registration to email delivery.

## Featured projects

### [OmniRouter](https://github.com/jashanpreetsinghdod/Multi-Agent-Router) · LLM gateway

One API, multiple model providers. If a provider fails before streaming starts, the router can switch to another provider without sending a partial answer to the client.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/failover-still.svg"><img src="./assets/failover.svg" width="100%" alt="Example request flow. Provider A fails, so OmniRouter tries provider B and succeeds."></picture>

`TypeScript` `Node.js` &nbsp; [Failover logic →](https://github.com/jashanpreetsinghdod/Multi-Agent-Router/blob/main/packages/router-core/src/cascade.ts)

### [BookingService](https://github.com/jashanpreetsinghdod/BookingService) · Concurrency

What if two people try to book the last room? I used Redis locks to coordinate competing requests and idempotency keys to handle retries during confirmation.

`TypeScript` `Redis` `Prisma` &nbsp; [Locking →](https://github.com/jashanpreetsinghdod/BookingService/blob/main/src/services/booking.service.ts)

### [SWE Agent](https://github.com/jashanpreetsinghdod/swe-agent) · Code repair

The agent finds relevant files, edits them, and runs tests in Docker. When a test fails, the debugger uses the error to guide the next edit.

`Python` `LangGraph` `Docker` &nbsp; [Workflow →](https://github.com/jashanpreetsinghdod/swe-agent/blob/main/backend/graph.py)

## My toolkit

<p align="center">
  <img src="./assets/languages.svg" width="348" alt="Languages — C++, TypeScript, JavaScript, Python">
  <img src="./assets/services.svg" width="348" alt="Backend and AI — Node.js, Express, FastAPI, LangChain">
  <img src="./assets/storage.svg" width="348" alt="Data — PostgreSQL, MongoDB, Redis, Prisma">
  <img src="./assets/tooling.svg" width="348" alt="Infrastructure — AWS, Docker, Git, Linux">
</p>

## Coding milestones

[![LeetCode Knight at 1,921 · 600+ problems solved across platforms · CodeChef 2 stars at 1,485](./assets/scores.svg)](https://leetcode.com/u/forearmssss/)

## Open source

**[Elastic · Kibana #313264](https://github.com/elastic/kibana/pull/313264)** — I proposed a way to document whole-number fields as `integer` in OpenAPI while keeping runtime validation unchanged.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/wave-still.svg"><img src="./assets/wave.svg" width="100%" alt=""></picture>

<p align="center">I produce music, play cricket, and keep believing this is Punjab Kings’ year.</p>
