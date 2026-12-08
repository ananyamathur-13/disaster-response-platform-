# ResQNet: AI-Assisted Disaster Response Platform

A concept and UI prototype for a platform that connects citizens, volunteers, responders and administrators during disasters such as floods and earthquakes.

hortlisted at the Qwickinnovate Ideathon, SRM Institute of Science and Technology.

> tatus: This repository contains a front-end UI prototype (`index.html`). The backend, AI and sensor integration described under "Proposed Architecture" are part of the project concept and are not yet implemented.

Problem
During disasters, affected people and relief teams lack a single place to report emergencies, verify what is real, find shelters and coordinate aid. False, duplicate or unverified reports slow down the response where it matters most.

What the Prototype Shows
A single-page, clickable UI mockup with five views:

- Citizen app: SOS button, emergency report form (text, image, video, voice), nearby shelters, live alerts and request tracking.
- Volunteer app:*task list with urgency levels and a navigation view for active tasks.
- Responder dashboard: prioritised tasks, route status (blocked and alternate routes) and an AI route suggestion panel.
- Admin command center: request statistics, live incident map, resource inventory and control actions.
- AI review screen: extracted details from raw reports, confidence scores, and confirm / edit / reject controls for human oversight.

All data in the prototype is sample data.

Key Ideas
- Human-in-the-loop review: AI-triaged reports are shown to a human reviewer, who can confirm, edit or reject them before dispatch. Low-confidence reports (for example, unclear locations) are flagged for verification.
- Multi-sensor verification: flood sensors, weather stations and seismic sensors trigger automatic alerts and corroborate citizen reports, reducing false and duplicate alerts.
- NGO and government integration: coordinated resource allocation and response across agencies.

Proposed Architecture (Planned)
| Layer | Technology | Role |
|---|---|---|
| AI services | Python, FastAPI | Report understanding, urgency and priority scoring, and other AI processing |
| Real-time layer | Node.js, Socket.io | Live map updates and notifications |
| Frontend | HTML, CSS, JavaScript (prototype) | Citizen, volunteer, responder and admin interfaces |
| Data inputs | Flood, weather and seismic sensors | Automatic alerts and report verification |

Pipeline: Emergency report → Ingestion → NLP extraction → Geo-location mapping → Priority scoring → Human review → Resource allocation → Dispatch and tracking.

How to Run the Prototype
1. Download or clone this repository.
2. Open `index.html` in any browser.

My Role
Contributed to the product concept: proposed multi-sensor verification (flood, weather and seismic sensors) to corroborate reports, the human-in-the-loop review step, and NGO and government integration. The UI prototype was built with AI-assisted development tools.

 Team
Ananya Mathur 
Avika Dixit 

Future Work
- Build the FastAPI AI service and Node.js/Socket.io real-time layer
- Integrate real maps and live location data
- Connect flood, weather and seismic sensor feeds
- Data-sharing channels for NGOs and government agencies
