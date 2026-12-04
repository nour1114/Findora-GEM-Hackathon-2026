# FINDORA

**Airport Child Safety & Family Reunification System**  
*Prevent · Respond · Reunite*

FINDORA is an early-stage product concept created by **Team Hack 067** for the **Grand Egyptian Museum Hackathon, Fourth Edition**. It explores how an airport could help prevent child-family separation, coordinate a response when a child is reported missing, and support safe reunification.

This repository contains the team's browser-based HTML/CSS/JavaScript prototype and the project presentation. It is a hackathon MVP/proof of concept, not a production-ready airport safety system.

## Try the prototype

- Open `index.html` locally in a modern web browser, or
- Publish the repository with **GitHub Pages** and open the published site.

The prototype is a single-page application and does not require a build step or package installation.

## The concept

FINDORA is organized around three connected pillars:

1. **Prevent**: register a child and parent/guardian details, provide a child wristband concept, and make safety guidance visible.
2. **Respond**: let staff simulate a wristband scan or submit a staff report, creating an in-page notification.
3. **Reunite**: show the child's available profile details to support staff in a simulated identification and case-resolution workflow.

The proposed ecosystem includes children, parents and families, airport employees, Safe Points, airport security, and operations teams.

## What's in this prototype

- Child registration form
- Child and parent photo selection with local preview
- Medical conditions and distinguishing-marks fields
- Generated child ID wristband display
- QR-style visual and simulated scan interaction
- Parent/child awareness guide
- Staff guide
- Safe Point signage concepts
- Staff report form, in-page notifications, and a mark-as-resolved action

## Important implementation notes

The current prototype is intentionally front-end only:

- It uses plain **HTML, CSS, and JavaScript** in `index.html`.
- Child records and notifications are held in JavaScript arrays in the current page session. They are not persisted to a database and are lost when the page is reloaded.
- The QR-like graphic is generated as an SVG visual. It is **not a standards-compliant, scannable QR code** and does not encode a real child profile URL or identifier payload.
- Scan and staff-report actions are simulations within the same browser session. They do not send alerts to other devices or airport systems.
- There is no authentication, backend API, database, access-control layer, or production security implementation.

**Privacy and safety:** Do not enter real children's personal information, photographs, medical details, or other sensitive data. This prototype is for demonstration with fictional test data only. A real deployment would require privacy-by-design, strict role-based access, secure storage and transmission, audit logging, operational procedures, and appropriate legal and airport-authority review.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Use fictional sample data to explore the registration, wristband, scan simulation, guides, Safe Points, and staff system sections.

No dependencies or build tools are required for the current prototype.

## Repository structure

```text
FINDORA/
├── index.html
├── README.md
├── docs/
│   ├── concept-and-workflow.md
│   └── prototype-scope-and-roadmap.md
├── presentation/
│   └── FINDORA-Hack067-Pitch.pdf
└── screenshots/
    └── prototype-overview.png
```

## Team

**Team Hack 067**

- Nour Elsayed
- Malak Mohamed
- Shahd Fathy
- Fady Maged
- Tarek Ramadan

## Project materials

- [Hackathon pitch presentation](presentation/FINDORA-Hack067-Pitch.pdf)
- [Concept and workflow](docs/concept-and-workflow.md)
- [Prototype scope and roadmap](docs/prototype-scope-and-roadmap.md)

## Status

**Current status:** Working front-end demonstration / hackathon prototype.  
**Next step:** Validate the workflow with relevant stakeholders before designing and implementing any real backend or operational integration.
