# İlayda Gül Bozdemir

Software engineer working across embedded systems, realtime web applications and game development.

I am studying Computer Engineering at İzmir Katip Çelebi University and serve as Tech Lead at GDG on Campus IKCU. I like work that sits close to the hardware or close to the user: firmware that has to stay safe when a sensor lies, and collaborative tools that have to stay correct when two people edit the same thing at once.

[LinkedIn](https://www.linkedin.com/in/ilaydabozdemir/) | [openpano](https://github.com/Ilaydabzdmr/openpano)

## What I work on

* **openpano:** An open-source, realtime collaborative board with Git-style version control for any kind of content. I design and build it end to end, from the board engine to the interface.
* **GDG on Campus IKCU:** As Tech Lead on the core team since September 2025, I run technical workshops, mentor members and coordinate engineering work on the chapter's projects, including code review for the chapter website.
* **Embedded firmware:** In August 2026 I worked as a software engineering intern at ELOCK2 in Germany on PIC firmware for smart access-control locks, covering motor control, battery protection and redundant sensor safety logic.

## Selected work

### openpano

A Milanote-style canvas with Git-style history: commits, diffs, branches, three-way merges and review-before-merge proposals for notes, tables, images, documents, files and code. Each board is a Durable Object on Cloudflare with SQLite storage; text is a Yjs CRDT so concurrent typing never loses work; files are deduplicated by content hash. A Go reference server with a write-ahead log and a gRPC gateway sits in the same repository. Live at [app.openpano.workers.dev](https://app.openpano.workers.dev).

### Race car telemetry

For the International Efficiency Challenge at Teknofest 2024 (TeamEfe), I built the electric race car's wireless telemetry: [Arduino firmware](https://github.com/Ilaydabzdmr/Telemetri-CAN-Communication-for-Vehicle) reads the CAN bus through an MCP2515 and sends it over LoRa E32 to the pit, where a [Windows Forms dashboard](https://github.com/Ilaydabzdmr/TelemetriApp) plots and logs it live. I later worked on STM32 firmware and CAN communication for IKC Racing's Formula Student car.

### PitWall

A [Formula 1 web platform](https://github.com/Ilaydabzdmr/pitwall) with live 2026 season data, race predictions, leaderboards and a top-down 2D racing game on real circuits where driver stats change the physics. React, Node.js, Express and MySQL.

### Emotion-aware robot

A [robot](https://github.com/Ilaydabzdmr/emotion-aware-snn-robot) that tells a gentle approach from an aggressive one: an Arduino measures distance, a Raspberry Pi turns approach speed into spike trains and a spiking neural network (Brian2) picks the reaction.

### Operating systems

Classic synchronization in C with pthreads and semaphores, including four deadlock-prevention strategies for dining philosophers ([gpu-dining](https://github.com/Ilaydabzdmr/gpu-dining)), and a comparison of named pipes and POSIX shared memory for multithreaded log streaming ([OP_Proje](https://github.com/Ilaydabzdmr/OP_Proje)).

## Experience

* **Software Engineer Intern, ELOCK2** (Germany, Aug 2026): PIC firmware in C (MPLAB X, XC8), automated firmware tests with watchdog and fuzz scenarios, bench testing with PICkit 4; Python data pipelines that processed more than 13,000 entries.
* **Full Stack Engineer Intern, FSD Yazılım** (remote, Aug 2025): web applications with HTML, CSS, JavaScript, Node.js and Java.
* **Software Team Member, IKC Racing** (Dec 2024 to Mar 2025): STM32 firmware, CAN-bus communication between ECUs, bench and in-vehicle validation.
* **Game Developer, GrinGate Studios** (Nov 2024 to Mar 2025): gameplay mechanics and level layout in Unreal Engine 5, Nanite and Lumen optimization, Blueprints prototyping.

## Engineering focus

* **Languages:** C, Embedded C, C++, C#, Java, Python, TypeScript, JavaScript, Go, SQL
* **Embedded:** STM32, PIC, Arduino, Raspberry Pi, CAN bus, LoRa, UART
* **Web and realtime:** React, Node.js, Express, WebSocket, Yjs, Cloudflare Workers and Durable Objects, Supabase, MySQL
* **Games and 3D:** Unreal Engine 5 (Nanite, Lumen, Blueprints), Blender
* **AI and data:** scikit-learn, OpenCV, Brian2, RAG, LLM APIs, Selenium, BeautifulSoup

## Collaboration

I am open to collaborating on embedded systems, realtime collaborative software and open-source tools. Contributions to openpano are welcome.
