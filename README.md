# İlayda Gül Bozdemir

**Software engineer: embedded systems, realtime web and game development.**

I study Computer Engineering at İzmir Katip Çelebi University and lead the technical side of GDG on Campus IKCU. I like work that sits close to the hardware or close to the user: firmware that has to stay safe when a sensor lies, and collaborative tools that have to stay correct when two people edit the same thing at once.

[LinkedIn](https://www.linkedin.com/in/ilaydabozdemir/) · [openpano](https://github.com/Ilaydabzdmr/openpano) · [Live demo](https://app.openpano.workers.dev) · İzmir, Türkiye

## Selected work

### [openpano](https://github.com/Ilaydabzdmr/openpano): version control for everything, on a realtime board

<a href="https://github.com/Ilaydabzdmr/openpano"><img src="https://raw.githubusercontent.com/Ilaydabzdmr/openpano/main/docs/images/board.png" width="720" alt="An openpano board with notes, a checklist, a table, colour swatches and a column"></a>

A canvas where notes, tables, images, documents, files and code get Git-style history: commits, diffs, branches, three-way merges with a per-field conflict screen, and proposals that are reviewed before they reach main. I designed and built it end to end.

* **Realtime:** one Durable Object per board on Cloudflare, SQLite storage, WebSocket hibernation; note text is a Yjs CRDT, so two people typing in the same note both keep their words.
* **Versioning:** content-addressed object store (SHA-256), field-level and Myers text diffs, branch merges with compare-and-swap.
* **Product:** 18 card types, projects with roles (viewer to owner), public directory, join requests, line comments in review.
* **Reference server in Go:** write-ahead log, snapshots, gRPC gateway with read-only replicas.

`TypeScript` `React` `Cloudflare Workers` `Durable Objects` `R2` `Yjs` `Supabase` `Go` `gRPC` `Playwright`

### Race car telemetry: from CAN bus to the pit wall

For the International Efficiency Challenge at Teknofest 2024 (TeamEfe), I built the electric race car's wireless telemetry. [Arduino firmware](https://github.com/Ilaydabzdmr/Telemetri-CAN-Communication-for-Vehicle) reads the CAN bus through an MCP2515 and sends frames over LoRa E32; in the pit, a [Windows Forms dashboard](https://github.com/Ilaydabzdmr/TelemetriApp) decodes, plots and logs them live. I carried this into STM32 firmware for IKC Racing's Formula Student car.

`Embedded C` `Arduino` `CAN` `LoRa` `C#` `WinForms`

### [PitWall](https://github.com/Ilaydabzdmr/pitwall): a Formula 1 platform with a playable race

Live 2026 season data, race predictions with leaderboards, and a top-down 2D racing game on real circuits where each driver's stats change the car's physics.

`React` `Node.js` `Express` `MySQL`

### [Emotion-aware robot](https://github.com/Ilaydabzdmr/emotion-aware-snn-robot): a spiking neural network that reads intent

An Arduino measures distance; a Raspberry Pi turns approach speed into spike trains, and a spiking neural network built with Brian2 decides whether the approach is gentle or aggressive and picks the robot's reaction.

`Python` `Brian2` `Raspberry Pi` `Arduino`

### Operating systems in C

[gpu-dining](https://github.com/Ilaydabzdmr/gpu-dining): dining philosophers with pthreads and semaphores and four deadlock-prevention strategies compared side by side. [OP_Proje](https://github.com/Ilaydabzdmr/OP_Proje): multithreaded log streaming over named pipes versus POSIX shared memory.

`C` `pthreads` `semaphores` `POSIX IPC`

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

## Education

**B.Sc. Computer Engineering · İzmir Katip Çelebi University**

## Engineering focus

* **Languages:** C, Embedded C, C++, C#, Java, Python, TypeScript, JavaScript, Go, SQL
* **Embedded:** STM32, PIC, Arduino, Raspberry Pi, CAN bus, LoRa, UART
* **Web and realtime:** React, Node.js, Express, WebSocket, Yjs, Cloudflare Workers and Durable Objects, Supabase, MySQL
* **Games and 3D:** Unreal Engine 5 (Nanite, Lumen, Blueprints), Blender
* **AI and data:** scikit-learn, OpenCV, Brian2, RAG, LLM APIs, Selenium, BeautifulSoup

## Collaboration

I am open to work on embedded systems, realtime collaborative software and open-source tools. Issues and pull requests on [openpano](https://github.com/Ilaydabzdmr/openpano) are welcome.
