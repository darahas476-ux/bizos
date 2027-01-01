 <div align="center">

# BizOS

**A business-centric operating system for Indian MSMEs.**

One connected view of your business, with people in control of every important decision.

[Live Demo](https://darahas476-ux.github.io/bizos/)

</div>

---

## Overview

BizOS is a hackathon project that explores a shared layer connecting customers, invoices, tasks, documents, and business activity through a **Business Graph**, with AI agents envisioned on top to coordinate routine work.

> **Project Status:** This is a concept prototype. The public website presents the vision and design direction. WhatsApp, voice, accounting, GST/DPDP monitoring, and autonomous AI agents are roadmap items, not implemented features.

## Problem

Small businesses run on disconnected tools: conversations in WhatsApp, accounts in accounting software, tracking in spreadsheets, and follow-ups in someone's memory.

The business owner ends up being the integration layer, which doesn't scale.

## Concept

BizOS links every conversation, payment, and commitment back to the relevant business record, then uses that shared context to:

- **Answer questions:** "How much did we sell this month?" or "Who needs a follow-up?"
- **Capture information:** Turn invoices and conversations into structured records.
- **Prioritize the day:** Surface overdue items, deadlines, and pending work.
- **Coordinate routine work:** Propose reminders, finance checks, and tasks.
- **Keep humans in control:** Require approval for sensitive actions.

## Architecture (Planned)

```text
Interfaces (Web · WhatsApp · Voice)
                 |
                 v
       Business Graph
 (Customers, Vendors, Invoices,
      Tasks, Documents)
                 |
                 v
        Business Memory
    (History and Searchable Context)
                 |
                 v
            AI Agents
 (Finance, Collections, Compliance,
         Communication)
                 |
                 v
       Human Approval Gates
                 |
                 v
       Outcomes and Feedback
```

*This diagram represents the intended architecture, not the services currently deployed.*

## Tech Stack

| Technology | Purpose |
|---|---|
| React + TypeScript | Frontend UI |
| Three.js | 3D and interactive visuals |
| Rust | Backend components |
| Python | Backend logic and AI experimentation |
| GitHub Pages | Demo hosting |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/darahas476-ux/bizos.git
cd bizos
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

> Ensure the commands match the scripts available in `package.json`. Backend components written in Rust or Python may require separate setup steps.

**Security:** Never commit API keys, credentials, or other sensitive information to the repository.

## Roadmap

- [ ] Business-record and document linking
- [ ] WhatsApp and voice interfaces
- [ ] AI-assisted collections and task coordination
- [ ] Compliance deadline tracking
- [ ] Human-approved workflow execution
- [ ] Outcome metrics (time saved, follow-through)

## Team

Built collaboratively during a hackathon. Contributions overlapped across the team.

| Name | Role | Contribution |
|---|---|---|
| **Darahas Thandra** | Full-stack Developer | Led website implementation across frontend and backend using React, TypeScript, Three.js, Rust, and Python. |
| **T. Vishwagnaya** | Project Orchestration and Development | Coordinated the team and played a key role in building the project and moving the work forward. |
| **Ashraf** | Media and Marketing | Created the product demo video and supported media and marketing presentation. |
| **[Abhijit](https://github.com/KAbhijith008-byte)** | UI/UX and Presentation | Contributed to frontend UI, X (Twitter) design and content, and the project presentation. |

## License

This project is **proprietary software. All rights reserved.**

Unauthorized copying, modification, distribution, or use of this software, via any medium, is strictly prohibited.

See the [LICENSE](LICENSE) file for the full terms and conditions.

For licensing inquiries, contact the project owner.

## Feedback

Feedback on the concept, UX, architecture, or implementation is welcome.

Open an issue or start a discussion in this repository.

---

<div align="center">

*Built collaboratively during a hackathon.*

**BizOS — Bringing business operations together.**

</div>
