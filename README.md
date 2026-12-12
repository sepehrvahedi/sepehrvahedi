## Sepehr Vahedi

Software engineer. Backend, distributed systems and ML infrastructure.<br>
MSc Software Systems Engineering at UCL. Available full-time from September 2027; eligible for the UK Graduate visa, no sponsorship needed.

[Website](https://sepehrvahedi.github.io) · [CV (PDF)](https://sepehrvahedi.github.io/assets/CV_Sepehr_Vahedi.pdf) · [LinkedIn](https://www.linkedin.com/in/sepehr-vahedi-8a8216216/) · [Email](mailto:sepehr.vahedi@gmail.com) · [Codeforces](https://codeforces.com/profile/Bruuh.)

I make production systems measurably faster, then prove they still give the same answers. I spent nearly four years at **Tapsi**, a ride-hailing and delivery super app with 10M+ monthly users, and was promoted to Senior Software Engineer in January 2024. I now work part-time at **PillSorted**, building Ask PillSorted (in development): an LLM agent that will answer patients' questions from their own pharmacy records.

[![My website: my portrait drawn live as text, with Big Ben's clock showing London time](site.jpg)](https://sepehrvahedi.github.io)

**[sepehrvahedi.github.io](https://sepehrvahedi.github.io)** draws my portrait as live text, then follows my career down a road from 2018 to London: tap a stop for the story and a live demo, from Dijkstra dispatch on a city map to the rate limiter I built at Tapsi.

### Selected results

| Result | What changed |
|--:|:--|
| **54×** | ETA model-server throughput, 70 → 3,800 requests/s per pod; median latency at peak 866 → 62 ms; outputs identical on 19,200 replayed requests |
| **24%&nbsp;→&nbsp;19%** | delivery ETA error (MAPE), after leading the team's first ML models into production with a data scientist |
| **−45%** | infrastructure cost, from a zero-downtime rewrite of the ride-request service (Node.js → Kotlin, Spring Boot, Project Reactor) |
| **2×** | daily deliveries, after an event-sourced Kafka backend for multi-delivery orders, built in a team of three |
| **6&nbsp;weeks** | to deliver a new school-transport backend for 12,000+ students, with one other engineer |

### Projects

**[probcast](https://github.com/sepehrvahedi/probcast)**: probabilistic forecasts for the 32 largest US stocks, tested month by month since 1990 using only data public at each date, scored against a CAPM anchor and checked for luck. Built for my MSc module, Financial Institutions and Markets. Python, FastAPI, React.

**[clackless](https://github.com/sepehrvahedi/clackless)**: removes keyboard noise from live calls on Teams, Zoom and Meet, on Windows, macOS and Linux. Typing while nobody talks gets 50+ dB quieter, with about 0.1 s of delay.

**[testgen-council](https://github.com/sepehrvahedi/testgen-council)**: my BSc thesis. Three LLMs write unit tests together: 86% statement coverage on 135 Python functions and 79% branch coverage on the 82 that have branches; role prompts made no measurable difference.

**[grad-tracker](https://github.com/sepehrvahedi/grad-tracker)**: every UK graduate role, ranked against your CV on your own laptop. A rule-based scorer that agrees with an LLM at 0.83 rank correlation, in under a second.

**[local-rate-limit](https://github.com/sepehrvahedi/local-rate-limit)**: per-user, per-API rate limiting as an Envoy Lua filter on Istio. An open-source rebuild of the limiter I introduced at Tapsi, which every external service adopted.

**[automatic-paper-critique](https://github.com/sepehrvahedi/automatic-paper-critique)**: four LLMs review a paper and rank each other's points in shuffled order; a Borda count merges them into one review.

### Also

Codeforces Candidate Master, max rating 2075 (top 1.5%). Iran National Olympiad in Informatics finalist, 2018 and 2019. Informatics olympiad teacher whose students won one gold and two silver national medals. Teaching assistant at Sharif University of Technology.

Kotlin · Java · Python · Go · C++ · Spring Boot · Kafka · gRPC · Kubernetes · Istio · AWS · NVIDIA Triton · PyTorch · Amazon Bedrock
