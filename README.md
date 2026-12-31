<div align="center">

<a href="https://kncn23.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner.svg" alt="Ata Kaan Can Olcay — Systems architecture and freelance web development" width="100%">
  </picture>
</a>

**Final-year Computer Engineering student @ Başkent University ('27)** — focused on **systems architecture**: I build
operating systems, databases and distributed systems from their parts up, mostly in **C, C++ and Go**. Also a **freelance web developer**.

[![Portfolio](https://img.shields.io/badge/portfolio-kncn23.github.io-c24c1b?style=flat-square&labelColor=14161a)](https://kncn23.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ata--kaan--can--olcay-6b6459?style=flat-square&labelColor=14161a)](https://www.linkedin.com/in/ata-kaan-can-olcay-0154a2208/)
[![Email](https://img.shields.io/badge/email-kaancanolcay%40gmail.com-6b6459?style=flat-square&labelColor=14161a)](mailto:kaancanolcay@gmail.com)
![Profile views](https://hits.sh/github.com/KNCn23.svg?style=flat-square&label=profile%20views&color=6b6459&labelColor=14161a)

</div>

---

## § 01 — Featured projects

**[mini-db](https://github.com/KNCn23/mini-db)** · [live ↗](https://kncn23.github.io/mini-db/)<br>
<sub>A SQL database from scratch in C — disk-backed B+tree, transactions and a write-ahead log with crash recovery. Tested against SQLite and on a simulated disk that loses power. The live demo runs it in your browser and draws the tree</sub>

**[riscv-emu](https://github.com/KNCn23/riscv-emu)** · [live ↗](https://kncn23.github.io/riscv-emu/)<br>
<sub>A RISC-V computer from scratch in C, and the small preemptive kernel that boots on it. Checked with the official riscv-tests. In the live demo you start tasks, crash one and watch the kernel share the CPU</sub>

**[raft-kv](https://github.com/KNCn23/raft-kv)** · [live ↗](https://kncn23.github.io/raft-kv/)<br>
<sub>A key-value store copied across several servers that keeps working when some of them crash. Raft from scratch in Go, tested on 2,000 simulated clusters that lose messages, split and lose power. In the live demo you crash the leader and watch the others elect a new one</sub>

**[f1-race-simulator](https://github.com/KNCn23/f1-race-simulator)** · [live ↗](https://kncn23.github.io/f1-race-simulator/)<br>
<sub>What if they had pitted two laps earlier? Replays the real 2024 Bahrain Grand Prix with one driver's stops changed, traffic included. TypeScript, zero dependencies. In the live demo you drag a pit stop and see the odds change</sub>

| | |
|---|---|
| **[neo-swarm](https://github.com/KNCn23/neo-swarm)** · [live ↗](https://kncn23.github.io/neo-swarm/)<br><sub>The near-Earth asteroid swarm — 6,800+ real orbits from NASA/JPL SBDB, close-approach watch mode, discovery timeline, 41k real stars. Zero dependencies</sub> | **[movie-recommendation](https://github.com/KNCn23/movie-recommendation)** · [live ↗](https://kncn23.github.io/movie-recommendation/)<br><sub>CineMatch — content-based recommender over 9,500+ films (TF-IDF + cosine similarity), instant search, posters, genre browsing, EN/TR. Zero dependencies, fully static</sub> |
| **[tinyml-keyword-spotting](https://github.com/KNCn23/tinyml-keyword-spotting)**<br><sub>End-to-end TinyML keyword spotting — log-mel features, a NumPy MLP, INT8 quantisation and a pure-C inference that matches it exactly</sub> | **[mini-tcp-stack](https://github.com/KNCn23/mini-tcp-stack)**<br><sub>A small, readable TCP/IP stack from scratch in C — Ethernet, ARP, IPv4, ICMP, TCP state machine, unit tests + Linux TAP demo</sub> |
| **[mini-rtos](https://github.com/KNCn23/mini-rtos)**<br><sub>AArch64 cooperative + preemptive RTOS — round-robin and priority scheduling, context switching, semaphores, on QEMU virt</sub> | **[aes-sca-sim](https://github.com/KNCn23/aes-sca-sim)**<br><sub>AES-128 side-channel attack simulator — synthetic power traces + Correlation Power Analysis key recovery</sub> |
| **[vehicle-routing-solver](https://github.com/KNCn23/vehicle-routing-solver)**<br><sub>Capacitated VRP / VRPTW solver built on Google OR-Tools — capacity, time windows, haversine maps, route plots</sub> | **[onnx-quant-benchmark](https://github.com/KNCn23/onnx-quant-benchmark)**<br><sub>FP32 / FP16 / INT8 ONNX model comparison for edge deployment — latency, size, accuracy across quantization modes</sub> |

<div align="center"><sub>… and more on <a href="https://github.com/KNCn23?tab=repositories">the repositories tab</a> or the <a href="https://kncn23.github.io">portfolio</a> — filterable by category.</sub></div>

## § 02 — Tech stack

<div align="center">

![C](https://img.shields.io/badge/C-14161a?style=flat-square&logo=c&logoColor=c24c1b)
![C++](https://img.shields.io/badge/C%2B%2B-14161a?style=flat-square&logo=cplusplus&logoColor=c24c1b)
![Go](https://img.shields.io/badge/Go-14161a?style=flat-square&logo=go&logoColor=c24c1b)
![Python](https://img.shields.io/badge/Python-14161a?style=flat-square&logo=python&logoColor=c24c1b)
![Java](https://img.shields.io/badge/Java-14161a?style=flat-square&logo=openjdk&logoColor=c24c1b)
![Spring](https://img.shields.io/badge/Spring-14161a?style=flat-square&logo=spring&logoColor=c24c1b)
![OpenCV](https://img.shields.io/badge/OpenCV-14161a?style=flat-square&logo=opencv&logoColor=c24c1b)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14161a?style=flat-square&logo=postgresql&logoColor=c24c1b)
![Git](https://img.shields.io/badge/Git-14161a?style=flat-square&logo=git&logoColor=c24c1b)

</div>

## § 03 — Experience

**Freelance** · Web developer · Jul 2026 – present · Ankara<br>
<sub>Built [maxytrip.com](https://maxytrip.com) with Görkem Varna and took it to production: a tour, activity and car-rental platform in four languages, covered by 553 unit and 97 end-to-end tests.</sub>

**BİTES — Defence & Aerospace Technologies** · Intern · Jan – Feb 2025 · Ankara<br>
<sub>Researched edge AI and developed an edge-AI project. The work was for the defense industry, so I can't share its details.</sub>

**Meteksan Savunma** · Intern · Aug 2024 · Ankara<br>
<sub>Developed CFAR (constant false alarm rate) radar applications: a system that takes raw radar data from MATLAB and finds the anomalies in it, written in C++.</sub>

**Kodfu** · Intern · Jul – Aug 2023 · Ankara<br>
<sub>Software development with a focus on code quality, optimization, and team collaboration. Participated in code reviews and project delivery.</sub>

**Nomatto** · Intern · Jul – Aug 2023<br>
<sub>Software development and design; testing, debugging, and project documentation.</sub>

## § 04 — Areas of interest

| | |
|---|---|
| **Systems Architecture**<br><sub>Operating systems, databases, distributed systems, networking</sub> | **Embedded Software & Edge AI**<br><sub>RTOS, AArch64, RISC-V, INT8 quantization, ONNX</sub> |
| **Web Development**<br><sub>Supabase, Cloudflare Workers, PostgreSQL, FastAPI, Spring Boot</sub> | **Constraint Programming & Optimization**<br><sub>CP-SAT, Google OR-Tools, scheduling systems</sub> |

## § 05 — GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=KNCn23&show_icons=true&bg_color=14161a&title_color=e2763f&icon_color=e2763f&text_color=c9c3b8&border_color=33373e&rank_icon=github">
  <img src="https://github-readme-stats.vercel.app/api?username=KNCn23&show_icons=true&bg_color=f6f3ec&title_color=c24c1b&icon_color=c24c1b&text_color=3a3d44&border_color=d8d2c6&rank_icon=github" alt="GitHub stats" height="165">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=KNCn23&layout=compact&bg_color=14161a&title_color=e2763f&text_color=c9c3b8&border_color=33373e&langs_count=8">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=KNCn23&layout=compact&bg_color=f6f3ec&title_color=c24c1b&text_color=3a3d44&border_color=d8d2c6&langs_count=8" alt="Top languages" height="165">
</picture>

<img src="https://raw.githubusercontent.com/KNCn23/KNCn23/output/github-snake.svg" alt="Contribution snake" width="100%">

</div>

---

<div align="center">

[**kncn23.github.io**](https://kncn23.github.io) · [**LinkedIn**](https://www.linkedin.com/in/ata-kaan-can-olcay-0154a2208/) · [**kaancanolcay@gmail.com**](mailto:kaancanolcay@gmail.com)

<sub>AKO-2026 · REV 2026.12 · Ankara, Türkiye — portfolio is bilingual (EN / TR)</sub>

</div>
