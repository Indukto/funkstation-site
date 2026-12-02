# Funk-Station und Smart City — Project Description

**P-Seminar Physik 2026/27 | Bodensee-Gymnasium Lindau (BOGY)**

> *"Gemeinsam für eine smarte Zukunft!"* — Together for a smart future!
> 
> 

## Executive Overview

**Funk-Station und Smart City** is a student-led engineering, physics, and civic-technology initiative carried out by the 11th-grade Physics Project Seminar (*P-Seminar Physik 2026/27*) at the **Bodensee-Gymnasium Lindau** under the guidance of physics teacher Andre Scherl. Combining classical electromagnetic wave theory with modern Internet-of-Things (IoT) telemetry and amateur/satellite radio engineering, the seminar pursues two complementary goals: designing and constructing an autonomous long-range radio station (*Funkstation*), and deploying a self-hosted **LoRaWAN sensor network** to monitor environmental and urban conditions across Lindau and the Lake Constance (*Bodensee*) shoreline.

Rather than treating physics as purely theoretical coursework, the project places students in the roles of system architects, hardware engineers, firmware maintainers, and project managers. From studying how electromagnetic waves detach from a dipole antenna to negotiating telemetry pilots with state environmental researchers and local industrial manufacturers, the seminar bridges classroom science with real-world infrastructure.

---

## Long-Term Vision & Scientific Ambition

At the heart of the project is an ambitious two-tier vision that connects local environmental stewardship with extreme-distance radio communication:

* **Global & Orbital Radio Milestones:** The seminar aims to build a capable radio ground station designed to establish contact with a **research station at the North Pole** (*Forschungsstation am Nordpol*) and, as a flagship milestone for the **500th anniversary of the Bodensee-Gymnasium Lindau**, achieve direct radio communication with the **International Space Station (ISS)**.


* **Smart City Lindau Infrastructure:** Closer to home, the team is building an open, low-power wireless sensor network across Lindau to measure urban and ecological indicators in real time, providing actionable data for environmental awareness and municipal innovation.


* **Physics Foundations:** Every hardware choice is grounded in physical principles. Students actively work through the electrodynamics of transmitting antennas—analyzing electric and magnetic field detachment, dipole radiation patterns, and wave propagation—using 3D simulations and custom technical schematics before moving into circuit assembly and field testing.

---

## Technical Architecture & Core Subprojects

The technical implementation is structured into three interlocking workstreams covering sensor telemetry, off-grid radio hardware, and environmental deployment.

### 1. LoRaWAN Network & Smart City Telemetry

To gather distributed environmental data across Lindau without relying on expensive cellular data plans or high-power Wi-Fi links, the seminar selected **LoRaWAN** (*Long Range Wide Area Network*) for its multi-kilometer range, minimal power draw, and straightforward sensor integration.

* **Environmental & Urban Sensing:** Distributed sensor nodes are planned to capture four primary categories of real-time data across Lindau and Lake Constance:


* **Air Quality:** Particulate matter (*Feinstaub*) and $\text{CO}_2$ concentrations
* **Microclimate:** Ambient air temperature and relative humidity
* **Hydrology:** Water levels (*Wasserstand*) in Lake Constance
* **Urban Livability:** Ambient brightness (*Licht*) and acoustic noise levels (*Geräuschpegel*)


* **Gateway Hardware:** Field gateways are built on **Raspberry Pi 4** single-board computers paired with **RAK2245** and **Waveshare SX1302 LoRaWAN Gateway HAT** concentrator boards (with initial gateway hardware already assembled and undergoing testing).
* **Centralized Fleet Management:** All Raspberry Pi gateways are provisioned, monitored, and updated over-the-air using **balenaOS** and **openBalena**, ensuring reliable remote maintenance once nodes are installed across the city.
* **Self-Hosted Network Server:** Instead of relying on public cloud brokers with strict device quotas, the seminar runs its own **ChirpStack** LoRaWAN Network Server on a **Hetzner** cloud server (initially leveraging server capacity provided by Andre Scherl). This guarantees full data sovereignty, unlimited sensor scalability, and complete architectural transparency.
* **Community Coverage Roadmap:** As a secondary expansion phase, the team plans to implement the **ChirpStack Packet Multiplexer** (pending compatibility verification with **Basics Station**) so that seminar gateways can simultaneously forward public traffic to **The Things Network (TTN)**—contributing free IoT infrastructure to the Lindau community and strengthening the project's public-utility profile for grant applications.

### 2. Autonomous Radio Station, MeshCore & Outdoor Enclosures

Alongside stationary LoRaWAN gateways, the team is developing off-grid wireless communication nodes and satellite ground hardware:

* **Solar-Powered MeshCore Repeaters:** Autonomous relay nodes combining solar panels, battery storage, and external antennas to extend resilient, decentralized mesh radio coverage without grid power.
* **Satellite Radio Assembly (*Satellitenfunk-Konstruktion*):** Dedicated transceiver and antenna components engineered for satellite tracking and orbital communication.
* **Weatherproof Mechanical Design:** Because outdoor nodes around Lake Constance face intense UV exposure, moisture, and seasonal temperature swings, students are designing custom CAD housing models tailored to protect sensitive electronics while maintaining RF transparency and thermal stability.

### 3. Lake Constance Monitoring & Strategic Pivot

Originally, the seminar envisioned mounting sensor nodes directly on buoys floating in Lake Constance to collect offshore water and weather data. Upon investigating regulatory requirements, the team learned that attaching third-party devices to maritime navigation marks (*Seezeichen*)—even those operated by research institutes—is strictly prohibited. Rather than stalling, the seminar pivoted toward shoreline installations and river tributary monitoring stations, opening the door to an institutional research collaboration.

---

## Institutional & Industrial Partnerships

A defining strength of *Funk-Station und Smart City* is its active engagement with scientific institutions and high-tech companies in the Lake Constance region:

* **Institut für Seenforschung (ISF) Langenargen / LUBW:** Following an on-site presentation by student representatives Vincent and a teammate, the seminar identified a concrete pilot opportunity with the Institute for Lake Research (part of the Baden-Württemberg State Institute for the Environment, LUBW). ISF currently monitors river tributaries using aging data loggers and a costly commercial LTE telemetry service, and is actively expanding its tributary stations—specifically two small measurement huts along the **Argen** and **Schussen** rivers. Because student-built sensors would first require lengthy calibration and verification, both sides explored a pragmatic first step: reading ISF's existing, calibrated sensors directly via **SPI** and transmitting the measurements over the seminar's self-hosted LoRaWAN network. Running the backend on seminar-controlled hardware addresses LUBW's strict data-security requirements, with a live proof-of-concept demo planned as the next milestone.
* **JT-elektronik GmbH (Lindau):** Specializing in technical inspection and measurement systems—including camera technology, sensor integration, electronics, control systems, and data acquisition—Lindau-based JT-elektronik responded enthusiastically to outreach led by Carina Striebel. Managing Director Dipl.-Kffr. Sonja Jöckel invited the seminar team to visit their Lindau facility for an initial planning meeting to explore how the company can support the project. Potential areas of collaboration include electronic components, cables, connectors, PCBs, microcontroller-sensor interfacing, weatherproof power solutions, and technical mentorship from company engineers.


* **rose plastic AG (Hergensweiler/Lindau):** Following coordination with Carina Striebel, HR representative Alina Scharmüller confirmed that rose plastic's technical departments can support the seminar with custom manufacturing processes—specifically **turning, milling, laser engraving, and grinding**, or alternatively **3D printing**—as well as an optional **monetary donation**. The seminar is finalizing CAD models for its solar-powered MeshCore repeater and satellite radio enclosures, alongside a consolidated hardware bill of materials, ahead of an on-site visit (factoring in rose plastic's holiday shutdown from December 24, 2026 through January 6, 2027).


* **Wenglor Sensoric (Tettnang):** Sensor manufacturer Wenglor offered the seminar a guided company tour (*Firmentour*) in Tettnang along with potential in-kind equipment donations (*Sachspenden*). The team is currently coordinating logistics, carpooling, and technical questions for a proposed visit on December 10, 2026 (while accounting for a scheduling overlap with class 11A's excursion to Munich).
* **Broader Regional Outreach:** Additional partnership inquiries have been submitted to **BWC Lindau**, **IFM**, and the **District of Lindau Disaster Control (*Katastrophenschutz*)** to explore civil-protection use cases for off-grid MeshCore and LoRaWAN communications (while an inquiry to NEO.SENS was politely declined due to capacity constraints).

---

## Team Organization & Responsibilities

The seminar operates like an interdisciplinary engineering startup, dividing responsibilities across specialized student workgroups supported by faculty oversight:

* **Project Leadership & Infrastructure (Andre Scherl):** Coordinates overall seminar milestones, drafts formal and informal funding applications, provides initial Hetzner server infrastructure for ChirpStack, and aligns hardware budgeting across subprojects.
* **Corporate Outreach & Communications (Carina Striebel, Lukas Grambs):** Manages external partner correspondence with regional companies, authored promotional flyer materials (complemented by visual branding and logo design by Lukas Grambs), and coordinates follow-ups on sponsorship and enclosure manufacturing.
* **LoRaWAN & Network Architecture (Valentin & Gateway Team):** Designs the end-to-end LoRaWAN topology, configures Raspberry Pi 4 + SX1302/RAK2245 gateways, manages balenaOS/openBalena deployment, and oversees ChirpStack and TTN Packet Multiplexer integration.
* **Institutional Research Liaison (Vincent & Presentation Team):** Leads technical discussions with the Institut für Seenforschung in Langenargen and coordinates SPI sensor-readout feasibility for the Argen and Schussen monitoring stations.
* **Radio Physics & Documentation (Nils):** Compiles theoretical guides, wave-propagation simulations, and technical illustrations on dipole radiation and electromagnetic wave detachment.
* **Public Pitching & Stakeholder Relations (Kosma & Pitch Team):** Prepares external presentations, financial overviews, and material roadmaps for community sponsors such as the Rotary Club.
* **Internal Coordination (Annika Beier & Seminar Cohort):** Tracks completed tasks, shares internal documentation, and collaborates on CAD enclosure modeling and hardware assembly.

---

## Roadmap, Milestones & Funding Structure

To transition from prototypes to field-ready systems, the seminar is working toward a structured sequence of technical and public milestones:

| Date | Milestone / Event | Key Objectives & Deliverables |
| --- | --- | --- |
| **December 3, 2026** | **Seminar Working Session** | Align hardware requirements and material lists ahead of the JT-elektronik meeting; assign CAD modeling tasks for outdoor enclosures. |
| **December 10, 2026** | **Wenglor Company Tour (Tettnang)** | Facility tour and technical Q&A regarding sensor technology and potential in-kind hardware support (coordinating attendance around 11A's Munich trip). |
| **Dec 18, 2026 – Jan 6, 2027** | **rose plastic Holiday Window** | Submit finalized enclosure CAD designs and hardware cost breakdown before/after rose plastic's annual shutdown (last shipping Dec 18; operations resume Jan 7, 2027).

 |
| **January 12, 2027** | **Rotary Club Lindau-Westallgäu Pitch** | Evening presentation (19:00, Hotel Gierer, Wasserburg) led by Kosma and co-presenters detailing progress, roadmap, and material funding needs. |
| **January 25, 2027** | ***Jugend forscht* Paper Deadline** | Optional submission of a focused research paper spinning off technical developments from the seminar. |
| **February 25–26, 2027** | ***Jugend forscht* Regional Competition** | Regional exhibition and defense in Augsburg for participating student researchers. |

### Funding & Donation Channel

Because the seminar is a public school initiative, financial contributions from sponsors and private supporters are administered transparently through the school's booster association (*Förderverein*) at **Sparkasse Schwaben-Bodensee** (IBAN: `DE10 7315 0000 0000 0077 57`, BIC: `BYLADEM1MLM`). All contributions require the strict payment reference **`P-Seminar Funk`** so that funds are earmarked exclusively for sensor hardware, radio transceivers, gateways, and enclosure prototyping.

Through the combination of open-source telemetry software, local industrial craftsmanship, and scientific collaboration on Lake Constance, *Funk-Station und Smart City* demonstrates how high school physics can evolve into durable, community-serving engineering.
