<div align="center">

<img src="assets/terminal.svg" alt="Sepehr Vahedi, software engineer in London. MSc at UCL, open to software engineering roles from September 2027." width="100%">

[![Website](https://img.shields.io/badge/sepehrvahedi.github.io-0b0e14?style=flat-square&logo=googlechrome&logoColor=4ade80)](https://sepehrvahedi.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sepehr-vahedi-8a8216216/) [![Email](https://img.shields.io/badge/sepehr.vahedi%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:sepehr.vahedi@gmail.com) [![Codeforces](https://img.shields.io/badge/Codeforces-Candidate%20Master%20·%202075-AA00AA?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/Bruuh.) [![CV](https://img.shields.io/badge/CV-PDF-4ade80?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://sepehrvahedi.github.io/assets/CV_Sepehr_Vahedi.pdf)

</div>

### Hi, I'm Sepehr 👋

I build **backend and ML-serving systems** that stay fast and correct under real traffic. I spent 3.5 years as a full-time engineer at **Tapsi**, a ride-hailing and delivery super app with 10M+ monthly active users, and was promoted to Senior Software Engineer in January 2024. I'm now doing an **MSc in Software Systems Engineering at UCL** and researching multi-agent LLM systems for software testing.

```kotlin
val sepehr = Engineer(
    location      = "London, UK",
    focus         = listOf("backend", "distributed systems", "ML infrastructure"),
    now           = "MSc Software Systems Engineering @ UCL",
    availableFrom = "2027-09",          // UK Graduate visa
    codeforces    = 2075,               // Candidate Master
)
```

### ⚡ Highlights

| Result | What I did |
|:--|:--|
| **54x** | ETA model-server throughput (70 → 3,800 req/s per pod) after removing a Triton serialisation bottleneck; outputs verified identical on 19,200 requests |
| **24% → 19%** | ETA error (MAPE) after taking the delivery domain's first ML models to production with shadow and switchback A/B rollouts |
| **−45%** | infrastructure cost from rewriting the ride-request service (Node.js → Spring Boot + Reactor) with zero downtime |
| **2×** | daily deliveries after launching multi-delivery orders on an event-sourced Kafka backend (1M+ events/day) |
| **84.6% / 92.5%** | line / branch coverage from TestCouncil, my multi-agent LLM test generator (36+ points over the best single model) |

### 📌 Featured

<table>
<tr>
<td width="50%" valign="top">

**[testgen-council](https://github.com/sepehrvahedi/testgen-council)** · BSc thesis<br>
Qwen, DeepSeek and Gemini agents write unit tests; an LLM synthesis step removes ~85% of redundant tests.<br>
`Python` `LLM agents` `testing`

</td>
<td width="50%" valign="top">

**[local-rate-limit](https://github.com/sepehrvahedi/local-rate-limit)** · built at Tapsi<br>
Per-user, per-API token-bucket rate limiting as an Envoy Lua filter on Istio, adopted by every externally facing service.<br>
`Envoy` `Istio` `Lua` `Kubernetes`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[automatic-paper-critique](https://github.com/sepehrvahedi/automatic-paper-critique)**<br>
Four LLMs critique a paper and cross-rank each other's points in shuffled order; a Borda count merges them into one review.<br>
`Python` `LLMs` `evaluation`

</td>
<td width="50%" valign="top">

**[VenueBooker](https://github.com/sepehrvahedi/VenueBooker)**<br>
Venue booking and management platform with a customer side and an owner dashboard.<br>
`Kotlin` `Spring Boot` `MongoDB` `Redis` `Kafka`

</td>
</tr>
</table>

### 🛠️ Stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)<br>
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=grpc&logoColor=white) ![NVIDIA Triton](https://img.shields.io/badge/NVIDIA_Triton-76B900?style=flat-square&logo=nvidia&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)<br>
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white) ![Envoy](https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### 🏆 Also

- **Codeforces Candidate Master** (max 2075, top 1.5%); Expert (max 1765) on my earlier account; 420+ problems solved
- **Iran National Olympiad in Informatics**: top-50 national finalist, 2018 and 2019
- **Informatics olympiad teacher** at NODET (2020–21): my students won one gold and two silver INOI medals; TA at Sharif for Advanced Programming

<sub>Everything here matches my <a href="https://sepehrvahedi.github.io/assets/CV_Sepehr_Vahedi.pdf">CV</a>. More at <a href="https://sepehrvahedi.github.io">sepehrvahedi.github.io</a>.</sub>
