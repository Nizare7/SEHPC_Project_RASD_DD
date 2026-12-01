# SEHPC — Eco-City Commute (ECC) [RASD & DD]

<p align="center">
  <b>Politecnico di Milano</b> — Academic Year 2023-2024<br>
  <b>Course:</b> Software Engineering for High Performance Computing (SEHPC)<br>
  <b>Evaluation:</b> Maximum Grade Achieved (7/7)
</p>

## 👥 Authors
* **Nizare El Ziani**
* **Lorenzo Fonnesu**
* **Andrea Grassi**

---

## 🌍 Project Overview
**Eco-City Commute (ECC)** is a Research & Development (R&D) software engineering project focused on the requirements analysis, specification, and architectural design of a high-performance urban mobility platform[cite: 4, 5]. 

The system aims to encourage sustainable public transportation and active mobility alternatives to reduce greenhouse gas emissions in urban areas by integrating real-time sensor streams, third-party transit schedules, and vehicle-sharing services[cite: 4].

## 📄 Documentation
This repository contains the complete formal engineering documentation, including the **Requirements Analysis and Specification Document (RASD)** and the **Design Document (DD)**[cite: 4, 5].

👉 **Read the full specification document here:** [`docs/Eco_City_Commute.pdf`](docs/Eco_City_Commute.pdf)

### Key Document Sections:
1. **Requirements Analysis:** Goals, scope, actors, comprehensive use cases (registration, route requests, booking, data fetching, and notifications), domain assumptions, and functional/non-functional requirements.
2. **System Design:** Distributed client-server architecture, component view, detailed sequence diagrams for all use cases, and storage tier distribution.
3. **Architectural Decisions:** Rationale behind the adoption of a Three-Tier model, Worker Pooling for path-finding, Kappa Architecture for real-time data streaming, and isolated database partitioning[cite: 5, 13, 14, 15, 21, 22].
