# Thistle & Rose - Reactive Operational Funnel & Secure Proposal Engine

[![Stack](https://img.shields.io/badge/Architecture-Vanilla%20%2B%20Tailwind%20v3-blue?style=flat-square)](#)
[![Design Philosophy](https://img.shields.io/badge/UX-Continuous%20State%20Funnel-purple?style=flat-square)](#)
[![Workflow](https://img.shields.io/badge/Workflow-Automated%20CRM%20Simulation-emerald?style=flat-square)](#)

A high-end, responsive web application spike built to automate client acquisition pipelines. It bridges the gap between client self-selection matrices and operational contract generation through an interactive, multi-stage state funnel.

---

## 🎯 The Product Concept: "The Just Eat of B2B Onboarding"

Traditional corporate procurement, custom quoting, and proposal writing are notoriously high-friction operations plagued by back-and-forth administration. This application was architected to challenge that status quo by applying modern B2C e-commerce design patterns to enterprise software. 

The core engineering thesis is simple: **Selecting premium business services should be as intuitive, immediate, and frictionless as ordering a meal online.** By treating operational deliverables as dynamic cart line-items, the system completely removes administrative drag, empowering a prospect to self-scope, self-invest, and generate a binding contract structure in under 60 seconds.

---

## 🔨 Solving the Field-Service "Time-to-Quote" Trap

In traditional field services and trades, consumer onboarding follows a notoriously inefficient loop. An owner travels to a site, takes manual measurements, returns home to calculate complex tier variables, manually drafts a document, and finally issues a quote days later. 

This delay introduces two severe business vulnerabilities:

*   **The Conversion Trap:** Time is money. While an owner is home processing calculations, competitors are issuing faster estimates. Getting in first with a professional, immediate quote secures the primary competitive advantage and establishes an elite first impression.
*   **The Cognitive Load and Burnout Factor:** Complex on-the-spot mathematics can be stressful or prone to manual error, while manual evening administration drains a business owner's personal time. 

### ⚡ The Pocket Toolkit Solution

This platform acts as an operational pocket toolkit that completely collapses this timeline:

*   **Immediate Computational Accuracy:** Complex pricing matrices are embedded directly into the client-side calculator, allowing anyone to input specifications in the field and get a precise, localised cost breakdown instantly.
*   **Instant Document Finalization:** The proposal generator instantly compiles the scope of work into a professional, secure digital artifact. 
*   **Zero Admin Drag:** Both the business owner and the client receive a finalised record before the operator has even left the property. 

By shifting administrative processing from a late-night chore to an automated, real-time transaction, this architecture completely eliminates administrative drain. This gives business owners their evenings and weekends back, allowing them to truly leave the job at the door.

---

## ⚙️ Architectural Intent & Strategy

Deploying heavy, state-managed frameworks too early can introduce premature complexity and unneeded dependency maintenance overhead. This repository serves as a lightweight static spike built to achieve three primary design principles:

1. **Continuous Tabular State Mapping:** Tracks interactive multi-tier array selections (`.service-checkbox`) in real-time, executing continuous mutations across string and float fields without requiring sub-page form re-entry.
2. **Dynamic Template Composition:** Maps user-defined inputs instantly into a semantic, print-ready document object template inside the global window space, injecting structural HTML formatting cleanly on form submission.
3. **Sequential Workflow Branching:** Models an event-driven business lifecycle pattern, transitioning state variables cleanly from initial estimation to formal document verification, and finally to a simulated downstream scheduling layer.

---

## 💎 Core Features & Engineering Highlights

### 📋 Bi-Directional State & Quote Syncer
* Monitors service array items using decoupled tracking parameters (`data-price` and `data-label`).
* Dynamic multi-selection parsing immediately formats pricing criteria using UK localisation parameters (£ currency strings) and pushes a clean layout directly to the project scope text area.
* Eliminates typical form fragmentation by ensuring that the user's interactive estimation is preserved across separate interface view contexts.

### 📜 Automated Investment & Deposit Engine
* Features a production-grade billing ledger block inside the document render layer that computes progressive investment metrics.
* Evaluates total gross income milestones and programmatically outputs a **50% deposit balance matrix**, generating clear upfront retainer obligations based entirely on the parsed client configuration.

### ⏱️ Sequential Downstream Scheduling Hub
* Connects document execution with follow-up routines, simulating a modern CRM hook through a multi-modal workflow bridge (`#proposal-modal` transitioning to `#follow-up-modal`).
* Captures the validated client name state to confirm secure file transit, mounting a quick reminder hook to schedule post-send contact loops automatically.

---

## 🎨 Design Philosophy: Visual Fluidity
* **Inter Font Scaffolding:** Employs a crisp, high-end sans-serif typography structure designed to replicate corporate contract sheets and SaaS billing boards accurately.
* **Restricted Contrast Highlights:** Limits core accents to deep mauve hues (`#6B21A8`) and soft rose notes (`#DB2777`) to give a premium aesthetic while keeping visual hierarchy highly readable.
* **Component Event Isolation:** Uses inline event halting (`event.stopPropagation()`) on auxiliary preview elements to stop sub-links from accidentally toggling core state checkboxes.

---

## 🛠️ Stack & Dependencies
* **Tailwind CSS Core Matrix** - Functional utility design tokens and smooth page transitions.
* **Lucide Icon Pack** - Minimalist vector vector imagery.
* **Vanilla DOM API** - Event-driven input parsing, dynamic string manipulation, and transition logic.

---

> 🧠 **Engineering Retrospective:** *This application successfully proves that rapid client-side scoping can replace complex manual processes. By automating data flows from estimation straight to contract layout, it demonstrates how intentional systems design can protect margins and eliminate administrative drag.*
>
> ---
>
> ### Nicola Berry
