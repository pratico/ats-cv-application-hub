# ATS CV & Job Application Hub — Zero-PII Resume Engine & Multi-Channel Application CRM

🇬🇧 / 🇺🇸 **ENGLISH** | [🇮🇹 Vai alla versione in Italiano](#-italiano)

[![Portfolio](https://img.shields.io/badge/Portfolio-antoniangeloflore.com-0d6efd?style=flat-square)](https://antoniangeloflore.com)
[![Stack](https://img.shields.io/badge/Stack-Node.js%20%7C%20Express%20%7C%20Handlebars%20%7C%20JSON%20Atomic-198754?style=flat-square)](https://github.com/pratico)
[![Privacy](https://img.shields.io/badge/Privacy-Zero--PII%20AI%20Workflow-dc3545?style=flat-square)](https://antoniangeloflore.com)

## Product Overview

**ATS CV & Job Application Hub** is a local-first web application built with **Node.js, Express, and Handlebars (`.hbs`)**, engineered to automate the entire job-application lifecycle: multi-template ATS-friendly PDF resume generation, delta-based application versioning, RSS/HTML job feed aggregation with deduplication, and **Zero-PII AI tailoring** without ever exposing personal contact data to external LLMs.

Instead of manually editing Word/PDF documents for every job post or losing track of dozens of applications across spreadsheets, the operator manages a single structured source of truth with one-click profile filtering, batch cover-letter generation, and full pipeline tracking.

**Target Audience:** Software engineers, independent consultants, career coaches, and HR/outplacement operators who need high-throughput, ATS-compliant resume tailoring with strict GDPR/privacy control.

## The Problem Solved

Running a structured, multi-channel job search creates recurring operational bottlenecks:

- **Manual CV duplication chaos:** Maintaining dozens of slightly different Word/PDF files leads to outdated contact details, formatting breaks, and wasted hours.
- **PII exposure to external AI tools:** Pasting full resumes into cloud LLMs leaks names, emails, phone numbers, and addresses.
- **Noisy, duplicate job feeds:** Aggregators repeat the same listings across multiple agencies and irrelevant locations.
- **Role-mismatch clutter:** Mixing non-technical certifications, shift availability, or irrelevant licenses into a senior engineering resume triggers instant ATS/recruiter rejection.

**ATS CV & Job Application Hub** solves these issues at the root: personal data lives in a single master profile, each application stores only its lightweight **delta**, AI prompts are strictly **Zero-PII** with deterministic local signature hydration, and one-click profile modes (such as **IT Profile Mode**) dynamically sanitize the output PDF.

<img width="1826" height="851" alt="image" src="https://github.com/user-attachments/assets/6450ff79-1d30-4fbc-82f6-09677f4501d0" />
**Dashboard overview (interface localized in Italian for the domestic market).**

## Operator Workflow

1. **Master Profile & Experience Pool:** Maintain personal details, certifications, languages, and a deduplicated pool of work experiences in local atomic JSON storage with automatic rotating backups (`.bak1`, `.bak2`).
2. **Job Feed Aggregation & Batch Extraction:** Sync RSS/Atom feeds or extract job cards directly from HTML listings with canonical URL deduplication, agency detection, zone exclusion, and custom keyword tagging.
3. **Zero-PII AI Tailoring:** Generate an anonymized prompt (stripping all personal identifiers) with sector-specific rules; import the structured JSON response to populate custom profile summaries, selected experiences, and cover letters—then hydrate real contact signatures locally.
4. **Multi-Template ATS PDF Preview & Dynamic Filters:** Preview and print across 6 ATS-ready Handlebars templates (`ATS Standard`, `ATS Agency`, `Classic`, `Classic Photo`, `Europass`, `Modern`) with live toggles for **IT Profile Mode** (auto-hides non-IT certs, licenses, and shift notes), privacy masking, and selective sections.
5. **Pipeline Tracking & Instant Cloning:** Track every application (`Applied`, `Replied`, `Interview` + date, `Archived/Impossible`) and clone any winning CV setup for new roles in one click.

## Key Features & Operational Benefits (ROI)

- **Delta Application Architecture:** Zero PDF files cluttering disk and zero master-CV duplication—each application stores only its tailored delta and merges dynamically in memory.
- **Strict Zero-PII AI Pipeline:** Personal identifiers never leave the local machine; placeholders are deterministically hydrated on save and render.
- **6 ATS-Friendly Handlebars Templates:** Clean, print-optimized HTML-to-PDF layouts engineered for both automated ATS parsers and human recruiters.
- **One-Click IT Profile Sanitizer:** Dynamically strips non-technical certifications, driver licenses, and shift-work notes while formatting remote availability and technical language proficiency—without altering the master profile.
- **RSS/HTML Aggregator & Batch Mode:** Deduplicates job posts by canonical URL, filters out unwanted zones/agencies, and prepares multi-application batches in minutes.
- **Zero-DB Atomic Persistence with Rotating Backups:** Atomic temp-file writes (`write` + `rename`) with automatic 2-version backup rotation and one-click UI restore.

## High-Level Technology Stack

- **Backend:** Node.js, Express, custom Handlebars (`.hbs`) template engine with shared helpers, Multer & `pdf-parse` for legacy PDF import.
- **Storage & Reliability:** Local atomic JSON storage (`sessions`, `master CVs`, `delta applications`, `experiences`, `RSS feeds`) with automatic `.bak1`/`.bak2` backup rotation and full snapshot export.
- **Frontend:** Bootstrap 5.3, Vanilla JS (zero heavy framework overhead), responsive tracking dashboard, and browser-native ATS PDF print engine.

## Requirements

- **Node.js** (v18+ recommended)
- Modern browser (Chrome/Chromium recommended for pixel-perfect A4 PDF export)

## Confidentiality Notice & B2B Inquiries

🔒 **Proprietary Software Asset (All Rights Reserved)**: This repository serves as a functional and architectural showcase within the Professional Portfolio (https://antoniangeloflore.com — **note:** *video pitches are currently in Italian; both the portfolio portal and B2B technical delivery are available in English*). For operational security and NDA compliance, the source code and internal data files are not publicly exposed.

🤝 **Custom B2B Pipelines & White-Label Inquiries:** Available for custom ETL/automation platforms, white-label SaaS licensing, and asynchronous technical consultations (no calls required). Connect via [antoniangeloflore.com](https://antoniangeloflore.com) or [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).

---

<a name="-italiano"></a>
## 🇮🇹 ITALIANO

# ATS CV & Job Application Hub — Motore CV Zero-PII e CRM Candidature Multi-Canale

## Panoramica del Prodotto

**ATS CV & Job Application Hub** è un'applicazione web **local-first** sviluppata in **Node.js, Express e Handlebars (`.hbs`)**, progettata per automatizzare l'intero ciclo di gestione delle candidature: generazione di CV PDF ATS-friendly multi-template, versioning a delta per singola azienda, aggregazione e deduplica di annunci RSS/HTML e adattamento AI **Zero-PII** senza mai inviare dati personali a LLM esterni.

Invece di duplicare decine di file Word/PDF o perdere traccia delle candidature su fogli sparsi, l'operatore gestisce un'unica fonte di verità con filtri dinamici per profilo, preparazione batch multi-annuncio e tracciamento completo della pipeline.

**Destinatari:** Sviluppatori, consulenti indipendenti, career coach e operatori HR/outplacement che necessitano di generare CV ottimizzati ATS ad alta velocità con pieno controllo della privacy (GDPR).

## Il Problema Risolto

Gestire una ricerca di lavoro strutturata su più canali comporta attriti costanti:

- **Caos da duplicazione CV:** mantenere decine di file PDF/Word porta a dati non aggiornati, impaginazioni rotte e ore perse.
- **Esposizione di dati sensibili verso l'AI:** incollare il CV completo in strumenti cloud espone nome, email, telefono e indirizzo.
- **Annunci duplicati e rumorosi:** gli aggregatori ripropongono le stesse offerte tra agenzie diverse e zone fuori target.
- **Rumore da profili misti:** lasciare certificazioni non tecniche, patenti o disponibilità a turni dentro un CV da sviluppatore penalizza immediatamente la selezione ATS.

**ATS CV & Job Application Hub** risolve questi problemi alla radice: l'anagrafica è centralizzata, ogni candidatura salva solo il proprio **delta variabile**, i prompt AI sono rigorosamente **Zero-PII** con idratazione locale della firma e la modalità **Profilo IT** ripulisce automaticamente il PDF con un clic.

<img width="1826" height="851" alt="image" src="https://github.com/user-attachments/assets/6450ff79-1d30-4fbc-82f6-09677f4501d0" />

## Come Funziona (Flusso Operativo Utente)

1. **Anagrafica Master e Pool Esperienze:** Gestione centralizzata di dati personali, certificazioni, lingue ed esperienze deduplicate su storage JSON atomico con backup rotativo automatico (`.bak1`, `.bak2`).
2. **Aggregazione Annunci RSS/HTML & Batch:** Sincronizzazione di feed RSS/Atom o estrazione diretta da pagine HTML con deduplica per URL canonico, riconoscimento agenzie, esclusione zone e tagging automatico.
3. **Adattamento AI Zero-PII:** Generazione di prompt anonimizzati (privi di dati identificativi) con regole di settore; importazione del JSON strutturato per profilo, esperienze selezionate e lettera di presentazione, con inserimento locale deterministico della firma reale.
4. **Anteprima PDF ATS Multi-Template e Filtri Live:** Rendering su 6 template Handlebars ottimizzati per stampa A4 (`ATS Standard`, `ATS Agenzia`, `Classico`, `Classico Foto`, `Europeo`, `Moderno`) con checkbox live per **Modalità Profilo IT** (esclusione automatica certificazioni non-IT, patenti e turni), offuscamento privacy e sezioni selettive.
5. **Tracking Pipeline & Clonazione Rapida:** Monitoraggio stati (`Candidato`, `Risposto`, `Colloquio` con data, `Impossibile`) e clonazione istantanea di un assetto CV vincente per nuovi annunci.

## Funzionalità Principali & Vantaggi Operativi (ROI)

- **Architettura a Delta:** Zero file PDF accumulati su disco e zero duplicazione del CV Master; ogni candidatura fonde in memoria anagrafica, master e personalizzazioni.
- **Pipeline AI Zero-PII:** Nessun dato personale viene inviato a servizi esterni; i segnaposto firma sono idratati localmente in modo deterministico.
- **6 Template ATS-Friendly:** Impaginazioni pulite e ottimizzate per parser ATS automatici e lettura rapida da parte dei recruiter.
- **Modalità Profilo IT in 1 Clic:** Ripulisce al volo il PDF da certificazioni non tecniche, patenti e turni, impostando disponibilità Full-Remote e inglese tecnico senza toccare l'anagrafica base.
- **Aggregatore RSS/HTML e Modalità Batch:** Deduplica per URL canonico, filtra agenzie e zone indesiderate e prepara candidature multiple in pochi minuti.
- **Persistenza Atomica Zero-DB con Backup Rotativi:** Scritture atomiche (`tmp` + `rename`) con rotazione automatica delle ultime 2 versioni e ripristino da interfaccia.

## Tecnologie Utilizzate (Ad Alto Livello)

- **Backend:** Node.js, Express, engine Handlebars (`.hbs`) custom con helper condivisi, Multer e `pdf-parse` per importazione PDF legacy.
- **Storage & Affidabilità:** Persistenza JSON atomica locale con rotazione automatica `.bak1`/`.bak2` ed export snapshot completo.
- **Frontend:** Bootstrap 5.3, Vanilla JS, dashboard tracking responsive e motore di stampa PDF ATS nativo.

## Requisiti

- **Node.js** (v18+ consigliata)
- Browser moderno (Chrome/Chromium consigliato per esportazione PDF A4)

## Nota di Riservatezza & Contatti B2B

🔒 **Asset Software Proprietario (Tutti i diritti riservati):** Questo repository ha finalità di presentazione funzionale e architetturale per il Portfolio Professionale ([https://antoniangeloflore.com](https://antoniangeloflore.com)). Per ragioni di sicurezza operativa e tutela dei dati personali (Zero-PII), il codice sorgente e i database locali non sono esposti pubblicamente.

🤝 **Automazioni B2B su Misura & Collaborazioni:** Disponibile per architetture backend/ETL personalizzate, tool operativi asincroni e licenze White-Label (operatività asincrona senza call).
* **Portfolio & Video Pitch Tecnici:** [https://antoniangeloflore.com](https://antoniangeloflore.com)
* **Contatto diretto su LinkedIn:** [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).
