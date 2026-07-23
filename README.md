# Open Source Readiness Office

## One-sentence benefit

Open Source Readiness Office helps organisations choose and introduce open technology with clear ownership and review steps.

## Live demo

[Watch the verified product walkthrough](docs/demo.webm).

## Screenshots

![Open Source Readiness Office overview](docs/screenshot.png)

## Main features

- Review open-source products in one decision board.
- Search by product, owner or stage.
- Add a new readiness assessment.
- Move decisions from draft to review and approval.
- Highlight high-priority products that need expert attention.
- Open a separate adoption guide page.

## Technology used

Vue powers the browser application. Java and Spring Boot provide the shared readiness service.

## Installation instructions

Install Java 21 or newer, Maven, Node.js and npm. Start the Java service with `cd backend && mvn spring-boot:run`. In another terminal run `npm ci && npm run dev`, then open the local address shown on screen.

## Commercial licensing/contact

This portfolio demonstration is not offered under an open-source licence. Contact Amitesh2022 through GitHub to discuss business use or a commercial licence.

## Business problem and users

Organisations often want more technology choice but need to understand ownership, support and security before adopting an open-source product. This workspace is useful for technology leaders, security reviewers, procurement teams and platform engineers.

## Key workflows

Users can browse the assessment board, search for a product, add an assessment, follow its review and read the adoption guide.

## Vue highlights

Vue provides separate pages, reusable screen sections, searchable information and live updates. Shared information remains consistent while users move through the product, and automated checks cover the central store.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates readiness assessments. It checks incoming information, returns clear errors, provides a health check and includes automated Java tests.

## Architecture and state flow

The browser calls the Java service on port 8082. The service checks and stores each assessment, then returns the saved result so the decision board updates.

## Accessibility and responsive behaviour

The product uses clear labels, readable status text and keyboard-friendly buttons. Its navigation, summaries and assessment rows adjust for narrow screens.

## Verification commands

Run `npm test`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains Vue pages, navigation and shared information. The `backend` folder contains the Java service. The `docs` folder contains the verified screenshot and video.

## Tradeoffs

The demonstration uses sample assessments held in memory. A production service would connect licence scanning, security findings, support plans and approval records.

## Roadmap

Future work could add licence checks, software bills of materials, support scoring, migration plans, reviewer comments and portfolio comparisons.
