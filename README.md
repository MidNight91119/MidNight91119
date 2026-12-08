<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/midnight-local.png">
  <img src="./assets/midnight-local.gif" width="960" alt="A local train with glowing windows crosses a river below Mount Fuji as cherry petals drift past.">
</picture>

# Ayush Bhagwat

I’m an AI engineer at **100xSchool** in Bengaluru. I write backend software in Go and spend a lot of time asking *“What happens if this runs twice?”*

I built **AyuOS** as a little desktop you can wander through. [Open my portfolio](https://ayushbhagwat.com) · [Put on a lo-fi cassette](https://ayushbhagwat.com/music) · [Explore my linked notebook](https://ayushbhagwat.com/knowledge)

## The Midnight Local · 夜行列車

At railway stations in Japan, you can collect ink impressions called *eki stamps*. Open a project stop for its stamp and the engineering behind it.

<details open>
<summary><strong>SignSide</strong> · How do you keep a signing avatar in sync with a video?</summary>

<img align="right" width="88" alt="SignSide station stamp" src="./assets/stamps/signside.png">

Our team won first prize at the OpenAI DevDay Exchange Community Hackathon in New Delhi with a sign-language avatar for YouTube. After the event I rewrote the backend in Go. It turns timed captions into a sign track and sends the first batch while the rest is still processing. Two viewers opening the same video in the same language share one job.

[Try the sign-track demo](https://ayushbhagwat.com/projects/signside) · [Read the Go code](https://github.com/MidNight91119/signstream-api-go)

<br clear="right">
</details>

<details>
<summary><strong>SimpleBank</strong> · What if two people pay each other at the same instant?</summary>

<img align="right" width="88" alt="SimpleBank station stamp" src="./assets/stamps/simplebank.png">

A transfer from A to B and another from B to A both need the same two account rows. SimpleBank locks them in a consistent order so the transfers can finish without deadlocking. The transfer and both ledger entries commit together in PostgreSQL.

[Follow a transfer through SimpleBank](https://github.com/MidNight91119/simplebank)

<br clear="right">
</details>

<details>
<summary><strong>Perps Exchange</strong> · When does a limit order tie up collateral?</summary>

<img align="right" width="88" alt="Perps Exchange station stamp" src="./assets/stamps/perps.png">

As soon as it enters the book. My Go exchange reserves margin for each accepted limit order and keeps bids and asks in price order. Matching, funding and liquidation are on the roadmap.

[Explore the order book](https://github.com/MidNight91119/perps-exchange)

<br clear="right">
</details>

<details>
<summary><strong>AI Support Agent</strong> · What if the model asks for the same refund twice?</summary>

<img align="right" width="88" alt="AI Support Agent station stamp" src="./assets/stamps/support.png">

The prototype has a Go HTTP server, an in-memory store and a client that decodes model tool calls. I’m working toward a refund workflow where a retry returns the original result and larger refunds wait for a person to approve them.

[Read the prototype and refund design](https://github.com/MidNight91119/ai-support-agent)

<br clear="right">
</details>

## Engineering background

At **Radisys (2023–24)** I worked on the Go control plane that provisioned bare-metal servers into Kubernetes clusters for Deutsche Telekom’s roughly 900-site fibre broadband rollout.

**Tools I use** · Go, PostgreSQL, MongoDB, Redis, gRPC, Kubernetes, Docker, AWS, Terraform and LLM tool calling.

I’m open to backend and backend AI roles, remote or in India. [Email me](mailto:ayushbhagwat921@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ayush-bhagwat-853695196/) · [X](https://x.com/aybuilds)
