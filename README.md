<!--
  Source readers get a note: the banner is clickable, and there is a small
  light at the bottom of the page. Everything here is plain SVG, no scripts.
-->
<p align="center">
  <a href="secret/README.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <img alt="Embedded systems, realtime web, game development" src="assets/banner-light.svg" width="880">
    </picture>
  </a>
</p>

# İlayda Gül Bozdemir

**Software engineer: embedded systems, realtime web and game development.**

I study Computer Engineering at İzmir Katip Çelebi University and lead the technical side of GDG on Campus IKCU. I like work that sits close to the hardware or close to the user: firmware that has to stay safe when a sensor lies, and collaborative tools that have to stay correct when two people edit the same thing at once.

<img src="assets/icon-mail.svg" width="16" height="16" alt=""> bzdmrilayda@gmail.com · <img src="assets/icon-globe.svg" width="16" height="16" alt=""> [openpano live](https://app.openpano.workers.dev)

## What I work on

* **openpano:** a realtime board where every card has Git-style history, branches and reviewed proposals. Open source, built end to end on Cloudflare Workers and Durable Objects.
* **Chit Chit:** a co-op multiplayer game I'm developing in Unity, headed for a Steam release.
* **GDG on Campus IKCU:** as Tech Lead I review pull requests for the chapter website and lead our multiplayer Unity game, where members pick up weekly tasks and ship them as pull requests.
* **Embedded systems:** firmware and telemetry for race cars and smart locks, from CAN bus frames to safety logic on PIC and STM32.

<p align="center"><img src="assets/divider.svg" width="880" alt="" title="Idle bus traffic."></p>

## Selected work

### [openpano](https://github.com/Ilaydabzdmr/openpano): version control for everything, on a realtime board


A canvas where notes, tables, images, documents, files and code get Git-style history: commits, diffs, branches, three-way merges with a per-field conflict screen, and proposals that are reviewed before they reach main. I designed and built it end to end.

* **Realtime:** one Durable Object per board on Cloudflare, SQLite storage, WebSocket hibernation; note text is a Yjs CRDT, so two people typing in the same note both keep their words.
* **Versioning:** content-addressed object store (SHA-256), field-level and Myers text diffs, branch merges with compare-and-swap.
* **Product:** 18 card types, projects with roles (viewer to owner), public directory, join requests, line comments in review.
* **Reference server in Go:** write-ahead log, snapshots, gRPC gateway with read-only replicas.

`TypeScript` `React` `Cloudflare Workers` `Durable Objects` `R2` `Yjs` `Supabase` `Go` `gRPC` `Playwright`

### Race car telemetry: from CAN bus to the pit wall

For the International Efficiency Challenge at Teknofest 2024 (TeamEfe), I built the electric race car's wireless telemetry. [Arduino firmware](https://github.com/Ilaydabzdmr/Telemetri-CAN-Communication-for-Vehicle) reads the CAN bus through an MCP2515 and sends frames over LoRa E32; in the pit, a [Windows Forms dashboard](https://github.com/Ilaydabzdmr/TelemetriApp) decodes, plots and logs them live. I carried this into STM32 firmware for IKC Racing's Formula Student car.

`Embedded C` `Arduino` `CAN` `LoRa` `C#` `WinForms`

### [Emotion-aware robot](https://github.com/Ilaydabzdmr/emotion-aware-snn-robot): a spiking neural network that reads intent

An Arduino measures distance; a Raspberry Pi turns approach speed into spike trains, and a spiking neural network built with Brian2 decides whether the approach is gentle or aggressive and picks the robot's reaction.

`Python` `Brian2` `Raspberry Pi` `Arduino`

<p align="center"><img src="assets/divider.svg" width="880" alt="" title="Idle bus traffic."></p>

## Experience

**Software Engineer Intern · ELOCK2** · Baden-Württemberg, Germany · Aug 2026
* Wrote PIC firmware in C (MPLAB X, XC8) for smart access-control locks: motor control, battery cutoff, and redundant multi-sensor safety logic with debouncing.
* Built C test harnesses with watchdog and fuzz scenarios, and verified the firmware on the bench with a PICkit 4.
* Built multithreaded Python pipelines (Selenium, BeautifulSoup, Claude API) that collected, cleaned and deduplicated more than 13,000 entries.

**Tech Lead, Core Team · Google Developer Groups on Campus IKCU** · İzmir · Sep 2025 to present
* Lead the chapter's engineering work: plan tasks, review pull requests and coordinate development of the chapter website.
* Run technical workshops and mentor members.

**Full Stack Engineer Intern · FSD Yazılım** · Remote, İstanbul · Aug 2025
* Built web application features with HTML, CSS, JavaScript and Node.js on the front and back end, plus Java.

**Software Team Member · IKC Racing (Formula Student)** · Dec 2024 to Mar 2025
* Developed STM32 firmware and CAN-bus communication between the car's ECUs, within Formula Student rules.
* Debugged on the bench and in the car with a logic analyzer and an oscilloscope.

**Game Developer · GrinGate Studios** · Part-time, remote · Nov 2024 to Mar 2025
* Built gameplay mechanics and level layouts in Unreal Engine 5, prototyping in Blueprints.
* Optimized scenes with Nanite, LODs and Lumen lighting.

**Software Team Member · Team Efe** · Oct 2023 to Jul 2024
* Built a C# Windows desktop app that shows the electric race car's telemetry live, for the Efficiency Challenge at Teknofest 2024.
* Parsed CAN-bus messages from the car's subsystems and designed views for diagnostics and system health.

## Education

**B.Sc. Computer Engineering · İzmir Katip Çelebi University**

<p align="center"><img src="assets/divider.svg" width="880" alt="" title="Idle bus traffic."></p>

## Engineering focus

* **Languages:** C, Embedded C, C++, C#, Java, Python, TypeScript, JavaScript, Go, SQL
* **Embedded:** STM32, PIC, Arduino, Raspberry Pi, CAN bus, LoRa, UART
* **Web and realtime:** React, Node.js, Express, WebSocket, Yjs, Cloudflare Workers and Durable Objects, Supabase, MySQL
* **Games and 3D:** Unity (multiplayer), Unreal Engine 5 (Nanite, Lumen, Blueprints), Blender
* **AI and data:** scikit-learn, OpenCV, Brian2, RAG, LLM APIs, Selenium, BeautifulSoup

## Collaboration

I am interested in collaborating on embedded systems, realtime collaborative software, multiplayer game development and open-source tools.

<p align="center"><img src="assets/divider.svg" width="880" alt="" title="Idle bus traffic."></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ilaydabzdmr/Ilaydabzdmr/output/snake-dark.svg">
    <img alt="Contribution graph with a snake eating the commits" title="It only eats what I committed." src="https://raw.githubusercontent.com/Ilaydabzdmr/Ilaydabzdmr/output/snake.svg">
  </picture>
</p>

<details>
<summary><sub>Second round</sub></summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ilaydabzdmr/Ilaydabzdmr/output/pacman-contribution-graph-dark.svg">
    <img alt="Contribution graph with a Pac-Man eating the commits" title="Same graph, different appetite." src="https://raw.githubusercontent.com/Ilaydabzdmr/Ilaydabzdmr/output/pacman-contribution-graph.svg">
  </picture>
</p>

</details>

<details>
<summary><sub>Changelog</sub></summary>

* Sensors: three of three agree.
* Watchdog: still being kicked.
* This section: nothing to report, which is the goal.

</details>

<p align="center"><a href="secret/led.md"><img src="assets/led.svg" width="12" height="12" alt="" title="heartbeat"></a></p>
