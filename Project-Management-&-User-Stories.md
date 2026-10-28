# 3. 📋Project Management & User Stories

This individual project was planned and developed with an **Agile (Scrum) workflow** adapted to a one-person team, using **Jira** to organize and track the work. User stories defined the features from the point of view of the people who use the website, and kept the work focused on what they need.

## Workflow

- **Product backlog:** **Epics → User stories → Subtasks.** Each epic is a big area of the website (Home, Solutions, Rates, Contact, Dashboard, Security…).
- **User stories** in the format *As a … I want … So that …*, with **acceptance criteria in Gherkin** (Given / When / Then) and story points.
- **Subtasks** for the frontend, the backend and the tests of each story, so both parts of a feature stay connected and progress is easy to follow.
- **Timeline:** every epic has a start and due date in the Jira timeline.
- **Definition of done:** the code is merged into `dev` through a Pull Request, the tests pass and the Jira issue is closed.

## Sprints

| Sprint | Dates | Goal |
| --- | --- | --- |
| 1 · Planning | 1 – 30 Sep | Requirements, backlog with epics and user stories, Figma (sketch, mockup and prototype), branding and first diagrams |
| 2 · Base and MVP | 1 – 19 Oct | Development environment (Docker, Spring Boot, Vue) and the MVP for the review of 19 October: Home, Solutions, Clients, Contact, login and protected routes |
| 3 · Panel and delivery | 20 – 30 Oct | Administration panel, rates wizard, exports, security (2FA, administrators, password confirmation), search and filters, Supabase, tests, documentation and presentation |
| 4 · Future improvements | after the delivery | Rate simulations log, email verification of new admins, demo details and a chatbot |

## Example user story

The stories are written in Spanish in Jira. This is **BGSI-48 · Envío del formulario de contacto**, translated:

> **As a** visitor **I want** to send a contact form saying which service I am interested in **so that** the business gets in touch with me.
>
> **Acceptance criteria:**
> - **Given** I fill in all the required fields, **When** I send the form, **Then** I see a confirmation message and the contact is saved.
> - **Given** I leave a required field empty, **When** I try to send the form, **Then** I see a validation message and the request is not sent.

Its subtasks covered the backend (`POST /api/contacts` with validation), the frontend (form, validation and confirmation) and the tests of both.

## Jira timeline

*Note: the Jira project is private, so the screenshots below document the timeline of the epics and the sprints.*

![Jira timeline 1](images/jira-timeline-1.png)

![Jira timeline 2](images/jira-timeline-2.png)

## Version control

- **Gitflow:** `feature/*`, `docs/*` and `chore/*` branches created from `dev`; `main` only receives `dev` at each delivery.
- Every change reaches `dev` through a **Pull Request** with a short description and the Jira key.
- **Conventional Commits** in English (`feat:`, `fix:`, `test:`, `docs:`, `chore:`…).

---

[← 2. 🚀Getting Started](Getting-Started) • [↑ 1. 🏠Home](Home) • [4. 🗺️Analysis and Diagrams →](Analysis-and-Diagrams)
