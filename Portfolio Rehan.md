<div align="center">

# Rehan Adi Satrya

**Software Engineer · Backend, Cloud & Security**

Bandung, Indonesia | [rehanadi.com](https://rehanadi.com) | [linkedin.com/in/rehan-adi](https://www.linkedin.com/in/rehan-adi/) | [github.com/rehanadi30](https://github.com/rehanadi30)

</div>

I build backend services, web platforms, and mobile apps and have worked across government, banking, energy, and e-commerce since 2021. I currently work at The Software Practice (ongoing project with a government client), and I hold a Master of Information Technology (Cyber Security) from The University of Melbourne.

Before that, I worked with SLB, Infosys Solusi Terpadu, the Nusantara Capital Authority (IKN), Segari, and Accenture.

<table>
  <tr><td><b>Backend</b></td><td>Java (Spring Boot), Python (FastAPI, Flask), Node.js, Go</td></tr>
  <tr><td><b>Web &amp; Mobile</b></td><td>TypeScript, React, Next.js, Angular, React Native, Android (Java), Flutter</td></tr>
  <tr><td><b>Data &amp; Cloud</b></td><td>PostgreSQL, MySQL, Redis, Qdrant, AWS, GCP, Cloudflare</td></tr>
  <tr><td><b>Security</b></td><td>OAuth/OIDC, JWT, SonarQube, Fortify, Splunk, penetration testing</td></tr>
</table>

> Some work is described without screenshots or client names because of NDAs. I am happy to share more on LinkedIn.

## Contents

- **[Work & Projects](#work--projects):** [The Software Practice](#the-software-practice) · [RehanQUI](#rehanqui) · [Social Pong](#social-pong) · [Bloomly](#bloomly) · [Premiere Padel](#premiere-padel) · [Spectre](#spectre) · [Artcert](#artcert) · [Financial Services App](#financial-services-app) · [SCALE-UP 2025](#scale-up-2025) · [Internet Banking](#internet-banking) · [IKN Montara](#ikn-montara) · [IKN Website](#ikn-website)
- **[Security & AI Research](#security--ai-research):** [Anomaly Detection with Autoencoders](#anomaly-detection-with-autoencoders) · [Personal Data Extraction from AI](#personal-data-extraction-from-ai)
- **[Prototypes & Hackathons](#prototypes--hackathons):** [Owlphabet](#owlphabet) · [LaporLaik](#laporlaik) · [Aetherium](#aetherium) · [Friendy](#friendy)
- **[Earlier Work](#earlier-work):** [Ganelove](#ganelove) · [Ruang Kita](#ruang-kita) · [Locale Co](#locale-co) · [SIY](#siy) · [Laundromath](#laundromath) · [Abitea](#abitea) · [8EH Radio ITB](#8eh-radio-itb) · [EventX.id](#eventxid) · [Find Your Tutor](#find-your-tutor)

---

## Work & Projects

### The Software Practice

**Software Engineer · Feb 2026 – Present**

(ongoing project with a government client)

> Screenshots are under NDA.

**Stack:** Java Spring Boot, MySQL, Redis, AWS (API Gateway, Load Balancing, SQS), SonarQube, Fortify

### RehanQUI

**Creator & Developer · 2026** · [rehanqui.rehanadi.com](https://rehanqui.rehanadi.com)

A study workspace for quantum computing. It puts a circuit composer, live visualisers, a PDF library, a notebook, and an AI tutor in one window. There is a full desktop and web app, and a public edition that runs entirely in the browser.

- Wrote a quantum simulator in TypeScript that handles up to 20 qubits in the browser, with an optional GPU worker for 21 to 29 qubits
- Keeps the circuit, Qiskit Python, and OpenQASM 3 in sync as you edit any of them
- Teaches through 11 modules with graded circuit labs, plus a 12-unit math lab
- Cites the source page for claims in courses generated from the user's own PDFs

**Stack:** TypeScript, Next.js, React, Three.js, Tauri, Python, FastAPI, Qiskit Aer, SQLite, Docker

<p>
<img src="images/rehanqui/01-studio.png" alt="RehanQUI studio with a teleportation circuit, Bloch spheres, and density matrix" width="49%">
<img src="images/rehanqui/03-math-lab.png" alt="Math lab unit on the Bloch sphere" width="49%">
<img src="images/rehanqui/02-grover-step.gif" alt="Stepping through Grover's search column by column" width="49%">
<img src="images/rehanqui/04-vqe-optimise.gif" alt="VQE and QAOA optimiser running" width="49%">
</p>

### Social Pong

**Creator & Developer · 2026**

A first-person 3D table tennis game for the browser, with Windows and Android versions. Play friends, random opponents, or bots with a mouse, a game controller, or your phone as the racket. Ranked wins count for your country.

- Built online singles and doubles, knock-out cups, spectating, and country rankings
- Turned the phone into a motion-controlled racket that pairs by QR code
- Created 14 venues, from a grand arena to an Indonesian village on Independence Day
- Handles weak connections and devices: seats are held for players who drop out, and graphics quality adjusts automatically

**Stack:** JavaScript, Three.js, Node.js, WebSocket, SQLite, Redis, Electron, Android, Docker

<p>
<img src="images/social-pong/02-arena.jpg" alt="Rally in the Grand Arena" width="49%">
<img src="images/social-pong/03-kampung.jpg" alt="Indonesian village venue on Independence Day" width="49%">
<img src="images/social-pong/04-fire.jpg" alt="Fire Ball mode" width="49%">
<img src="images/social-pong/01-menu.jpg" alt="Social Pong main menu" width="49%">
<img src="images/social-pong/05-picker.jpg" alt="Choosing an arena" width="49%">
<img src="images/social-pong/06-mobile.jpg" alt="Touch controls on a phone" width="49%">
</p>

### Bloomly

**Full Stack Mobile Developer · Team project · 2026**

A community crowdfunding app where supporters can see what their contributions lead to. Community teams run campaigns and post updates, while partners contribute and follow the stories of the people who benefit. The screenshots use sample data.

- Built community posts, comments with mentions, and a rich text editor
- Built campaigns, project timelines, drafts, and donation and contribution pages
- Added app translation, and improved search, notifications, and community chat

**Stack:** React Native, Expo, TypeScript, Convex, Redis, Better Auth, Tailwind CSS, Cloudflare R2, Stream Chat

<p>
<img src="images/bloomly/01-home.png" alt="Bloomly home feed with a campaign update" width="24%">
<img src="images/bloomly/02-campaign.png" alt="Bloomly campaign page with its timeline" width="24%">
<img src="images/bloomly/03-contributions.png" alt="Bloomly volunteer and donation options with progress" width="24%">
<img src="images/bloomly/04-comments.png" alt="Bloomly post with its linked campaign and comments" width="24%">
</p>

### Premiere Padel

**Frontend Developer · Team project · 2026** · [premierepadel.com](https://premierepadel.com)

An editorial-style website for a padel lifestyle brand in Jakarta, covering its story, events, racket collection, and private viewings.

- Set up the Next.js frontend and its design system
- Built the homepage, The House, Chapters, Collection, and Book a Viewing pages
- Made CMS edits go live without a redeploy, while pages stay static and fast

**Stack:** Next.js, TypeScript, Tailwind CSS, Framer Motion, Strapi CMS, Cloudflare Workers, Resend

<p>
<img src="images/premiere-padel/01-home.png" alt="Premiere Padel homepage" width="49%">
<img src="images/premiere-padel/02-the-house.png" alt="Premiere Padel The House page" width="49%">
<img src="images/premiere-padel/03-chapters.png" alt="Premiere Padel Chapters page" width="49%">
<img src="images/premiere-padel/04-viewing.png" alt="Premiere Padel private viewing form" width="49%">
</p>

### Spectre

**Creator & Developer · 2026**

A personal AI assistant on Telegram that looks up relevant information before it answers (retrieval-augmented generation). It is powered by Hermes Agent, with vector search in Qdrant and long-term data in PostgreSQL.

> Telegram is the only interface, so there are no screenshots of a separate app.

**Stack:** Cloudflare Workers, Qdrant, PostgreSQL, Redis, Telegram API, DeepSeek

### Artcert

**Full Stack & Cloud Architect · 2025**

A digital art registry that gives artists proof of ownership. They can register and verify a work, then transfer its ownership with a clear audit trail.

> Screenshots are under NDA.

**Stack:** Java Spring Boot, React, PostgreSQL, Redis, JWT, AWS (S3, Elastic Beanstalk)

### Financial Services App

**Client project · 2025**

An internal mobile app for a financial services company, with role-based access, financial dashboards, and approval workflows. The client's name is confidential.

> Screenshots are under NDA.

**Stack:** React Native, PostgreSQL, Redis, AWS

### SCALE-UP 2025

**SLB · Software Engineer (Contract) · Nov 2024 – Mar 2025**

The web platform for a geo-energy machine learning hackathon organized by SLB and the SPE Java Indonesia Section. It includes a public landing page and a participant panel.

- Designed the complete design system and built the platform across frontend and backend
- Built the APIs for sign-in, team management, file submissions, scoring, and the leaderboard
- Built a Python autograder that scores submitted solutions
- Supported 130+ concurrent participants with 99.9%+ availability

**Stack:** Angular, Tailwind CSS, Java Spring Boot, Python, PostgreSQL, Redis, AWS

<p>
<img src="images/scale-up/01-landing.png" alt="SCALE-UP 2025 landing page" width="49%">
<img src="images/scale-up/02-about.png" alt="SCALE-UP 2025 about section" width="49%">
<img src="images/scale-up/03-leaderboard.png" alt="Leaderboard with sample data" width="49%">
<img src="images/scale-up/04-submission.png" alt="Solution submission page with sample data" width="49%">
</p>

### Internet Banking

**Infosys Solusi Terpadu · Backend Engineer (Freelance) · Apr 2023 – Jan 2024**

An internet banking service for a major Indonesian bank.

- Delivered 10+ features across transaction, audit, and user services
- Cut API response time by nearly 50% by improving algorithms and database queries

> Screenshots are under NDA.

**Stack:** Java Spring Boot, PostgreSQL, Redis, AWS, OKD, Jenkins

### IKN Montara

**Nusantara Capital Authority · ICT Consultant (Freelance) · 2023**

An app that lets stakeholders and investors follow the construction progress of Nusantara, Indonesia's new capital city. I built it end to end, with JWT authentication, object storage, and load-balanced APIs.

> Screenshots are under NDA.

**Stack:** React, FastAPI (Python), PostgreSQL, Redis, MinIO, AWS

### IKN Website

**Nusantara Capital Authority · ICT Consultant (Freelance) · 2023**

Pages for the official website of the Nusantara Capital Authority: a landing page where the public voted for the new capital's logo from five finalists, and a careers page for recruitment announcements.

<p>
<img src="images/ikn-vote/01-landing.jpg" alt="IKN logo voting landing page" width="49%">
<img src="images/ikn-vote/02-logo-options.jpg" alt="Five finalist logos for Nusantara" width="49%">
<img src="images/ikn-vote/04-prize.jpg" alt="Voting prize section" width="49%">
<img src="images/ikn-careers/02-announcements.jpg" alt="IKN careers page with recruitment announcements" width="49%">
</p>

---

## Security & AI Research

Projects from my master's degree at The University of Melbourne, where I focused on adversarial machine learning.

### Anomaly Detection with Autoencoders

**2025**

A deep learning system that learns what normal network traffic looks like, then flags activity that does not fit. The goal is to catch new threats that signature-based tools have no record of.

> Research project with no user interface.

**Stack:** Python, TensorFlow, PyTorch, Scikit-learn, Pandas, Docker

### Personal Data Extraction from AI

**2025**

Research into how large language models can leak personal data from their training sets. It tested prompt-based extraction and membership inference attacks, to understand the privacy risks and how to reduce them.

> Research project with no user interface.

**Stack:** Python, PyTorch, Transformers, OpenAI API

---

## Prototypes & Hackathons

### Owlphabet

**Developer · Team Champione · 2025** · [LinkedIn post](https://www.linkedin.com/posts/rehan-adi_activity-7401236018550562816-FXWu)

🏆 **Most Aesthetic Solution and Top 5 finish, 2025 FEIT Hackathon Festival, The University of Melbourne**

Learning games for children aged 3 to 10, designed to support early dyslexia detection. Children play short reading and memory games, and a teacher dashboard shows how results and risk levels could be followed.

- Built 8 games covering rhyming, phonemes, syllables, rapid naming, memory, spelling, and tracing
- Added webcam eye tracking during play, along with response time and error analysis

**Stack:** React, Tailwind CSS, WebGazer.js, Web Speech API, Firebase Hosting

<p>
<img src="images/owlphabet/01-menu.png" alt="Owlphabet main menu" width="49%">
<img src="images/owlphabet/02-games.png" alt="Owlphabet game selection" width="49%">
<img src="images/owlphabet/03-rhyme-time.png" alt="Rhyme Time River game" width="49%">
<img src="images/owlphabet/06-teacher-dashboard.png" alt="Teacher dashboard with sample data" width="49%">
</p>

### LaporLaik

**Android Developer · 2024 – 2025**

An Android prototype for a defence-sector organization to report aviation safety incidents and manage personnel certifications. It covers photo reports, assignment and follow-up of each incident, personnel search by qualification, and separate views for each role. The screenshots use sample data, with names and the client's logo removed.

**Stack:** Java, Android Studio, PostgreSQL, Firebase

<p>
<img src="images/laporlaik/01-dashboard.png" alt="LaporLaik dashboard with an incident summary chart and menu" width="24%">
<img src="images/laporlaik/02-report.png" alt="LaporLaik incident report form" width="24%">
<img src="images/laporlaik/03-assignment.png" alt="LaporLaik incident assignment and follow-up form" width="24%">
</p>

### Aetherium

**2025**

A Web3 project for creating virtual idol groups as NFTs.

> Screenshots are under NDA.

**Stack:** Solidity, AWS

### Friendy

**Hackathon project · Team of three · 2024** · [LinkedIn post](https://www.linkedin.com/posts/rehan-adi_friendy-my-latest-project-this-was-supposed-ugcPost-7233163987591315456-AmjI/)

An Android app that helps international students in Australia make friends outside class. Our team built it as a hackathon project.

- Turns a user's photo into a cartoon avatar that follows their face in real time during video calls
- Matches people by comparing the interests they write about, using a text similarity model
- Shows friends on a live map, with chat built in

**Stack:** Java, Android Studio, Firebase, Python, Flask, OpenCV, Redis, Mapbox

<p>
<img src="images/friendy/01-match.jpg" alt="Friendy matching screen with a similarity score" width="24%">
<img src="images/friendy/02-avatar-tracking.jpg" alt="Cartoon avatar placed over a user's face" width="24%">
<img src="images/friendy/03-map.jpg" alt="Friendy live map with an avatar" width="24%">
</p>

---

## Earlier Work

### Ganelove

**Android Developer · Undergraduate final project, ITB · 2022**

A dating and social app for students of one Indonesian university. Every user is verified as a student, and I built custom security libraries for the app.

**Stack:** Java, Android Studio, Firebase, Redis, JWT, JUnit

<p>
<img src="images/ganelove/01-login.jpg" alt="Ganelove login screen" width="19%">
<img src="images/ganelove/02-profile.jpg" alt="Ganelove profile screen" width="19%">
<img src="images/ganelove/03-searching.jpg" alt="Ganelove match searching screen" width="19%">
<img src="images/ganelove/05-chat.jpg" alt="Ganelove chat screen" width="19%">
</p>

### Ruang Kita

**Android Developer · 2022**

An internal app for daily site activities at [PT KPP Mining](https://www.kppmining.com/). It covers QR check-in, permits, incident reports, medical records, tool procurement, and induction tests reviewed by safety admins. The screenshots use sample data.

**Stack:** Java, PostgreSQL, Redis, SQLite, Firebase, AWS, React

<p>
<img src="images/ruang-kita/01-home.png" alt="Ruang Kita home screen with QR check-in, permit status, and modules" width="24%">
<img src="images/ruang-kita/02-induction.png" alt="Ruang Kita list of induction tests" width="24%">
<img src="images/ruang-kita/03-reports.png" alt="Ruang Kita safety report summary chart and report types" width="24%">
<img src="images/ruang-kita/04-equipment.png" alt="Ruang Kita protective equipment requests with approval status" width="24%">
</p>

### Locale Co

**Android Developer · 2021**

A travel app for Banyuwangi, East Java, with places to visit, ratings, tickets, car rental, and tour guides.

**Stack:** Java, Android Studio, Firebase, Redis

<p>
<img src="images/locale-co/01-home.jpg" alt="Locale Co home screen" width="24%">
<img src="images/locale-co/02-place-detail.jpg" alt="Locale Co place detail and ticket booking" width="24%">
<img src="images/locale-co/03-place-list.jpg" alt="Locale Co list of tourism spots" width="24%">
<img src="images/locale-co/04-bookings.jpg" alt="Locale Co bookings screen" width="24%">
</p>

### SIY

**2021**

An academic assessment system for the Faculty of Mechanical and Aerospace Engineering (FTMD) at Bandung Institute of Technology (ITB).

> Screenshots are under NDA.

**Stack:** React, TypeScript, Redis, GCP

### Laundromath

**Physics Engineer**

A puzzle platformer where players work out which tools they need to clear each level. Made for Agate's MBKM Game Academy.

**Stack:** Unity, C#

<p>
<img src="images/laundromath/01-gameplay.jpg" alt="Laundromath gameplay with moving platforms" width="49%">
<img src="images/laundromath/02-gameplay.jpg" alt="Laundromath gameplay at ground level" width="49%">
</p>

### Abitea

**Website Programmer** · [abitea.id](http://abitea.id)

The official website of a tea supplier from West Java, presenting its products, supply regions, and export reach.

**Stack:** WordPress, Redis, AWS, mail service

<p>
<img src="images/abitea/01-home.jpg" alt="Abitea homepage" width="49%">
<img src="images/abitea/03-supply.jpg" alt="Abitea supply map" width="49%">
</p>

### 8EH Radio ITB

**Technic Manager · 2020**

A new website for ITB's oldest community radio, built during the pandemic so the station could broadcast online and publish articles.

**Stack:** WordPress, Redis, AWS, Icecast

<p>
<img src="images/8eh-radio/01-home.jpg" alt="8EH Radio ITB homepage" width="49%">
<img src="images/8eh-radio/02-stream.jpg" alt="8EH Radio ITB live stream player" width="49%">
</p>

### EventX.id

**Website Programmer · 2020**

A website for managing, promoting, and selling tickets to events across Indonesia.

**Stack:** WordPress, Redis, AWS

<p>
<img src="images/eventx/01-home.jpg" alt="EventX.id homepage with a featured event" width="49%">
<img src="images/eventx/03-event-detail.jpg" alt="EventX.id event detail page" width="49%">
</p>

### Find Your Tutor

**Android Developer · 2020**

An Android app for finding a tutor, booking a study session, and leaving a review. Students can search by name, subject, or city, and the app blocks time slots that have passed or clash with another booking. The screenshots use sample data.

**Stack:** Java, Android Studio, SQLite

<p>
<img src="images/find-your-tutor/01-search.png" alt="Find Your Tutor search screen with subject filters" width="24%">
<img src="images/find-your-tutor/02-tutor-detail.png" alt="Find Your Tutor profile page with rating and reviews" width="24%">
<img src="images/find-your-tutor/03-booking.png" alt="Find Your Tutor session booking screen" width="24%">
<img src="images/find-your-tutor/04-schedule.png" alt="Find Your Tutor session history" width="24%">
</p>
