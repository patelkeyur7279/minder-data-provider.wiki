# Minder Data Provider

[![npm version](https://img.shields.io/npm/v/minder-data-provider.svg)](https://www.npmjs.com/package/minder-data-provider)
[![CI](https://img.shields.io/github/actions/workflow/status/patelkeyur7279/minder-data-provider/ci.yml?branch=main&label=tests)](https://github.com/patelkeyur7279/minder-data-provider/actions/workflows/ci.yml)

### The universal React data layer

UI → `MinderDataProvider` → any backend, local data, or service. One API call to enterprise. One hook for fetching, auth, and caching. One CLI command for certified third-party integrations. One config for plugins, secrets, and edge-safe server handlers — when you need them, and not before.

* * *

## Table of Contents

1. **[1 Getting Started](01-Getting-Started)**
   1. [1.1 Usage Guide](01.1-Usage-Guide) — This guide covers how to use Minder Data Provider functionalities, detailing how to use each hook with code snippets.
   2. [1.2 Configuration Guide](01.2-Config-Guide) — This guide explains how to configure minder-data-provider with examples and all available options.
   3. [1.3 Examples](01.3-Examples) — Comprehensive examples for Minder Data Provider 2.2.0.
   4. [1.4 Data Fetching Approaches](01.4-Data-Fetching-Approaches) — Scenario: You need to fetch user data from an API Question: Should I use minder(), useMinder(), or useOneTouchCrud()?
   5. [1.5 Feature Code Snippets](01.5-Feature-Code-Snippets) — Complete guide showing how to use every feature with real code examples from our 5 platform examples.
2. **[2 Features](02-Features)**
   1. [2.1 Features & Capabilities](02.1-Features) — The single authoritative reference of everything minder-data-provider can do as of 2.2.0. The library is a data provider for React / Next.js / React Native /...
   2. [2.2 Advanced Features](02.2-Advanced-Features) — Deep dive into Minder Data Provider's advanced capabilities.
   3. [2.3 Local-First Data](02.3-Local-First) — useMinder can persist a query's last-known-good result to on-device storage and serve it back when the network isn't available. This is opt-in, per-hook-call...
   4. [2.4 Dynamic Imports & Context Configuration](02.4-Dynamic-Imports)
3. **[3 Platforms](03-Platforms)**
   1. [3.1 Platform Guide](03.1-Platform-Guide) — Comprehensive guide for cross-platform development with Minder Data Provider.
   2. [3.2 Next.js App Router](03.2-Nextjs-App-Router) — Status (R-03 audit, 2026-07-19; directive fix 2026-08-26). Works today with the standard "use client" provider pattern below. The hooks and provider are corr...
   3. [3.3 Edge Runtimes](03.3-Edge) — Status (2026-07-21): Confirmed for Cloudflare Workers/workerd. The pure minder() data path with transport: 'fetch', JWT auth, and webhook verification now ha...
   4. [3.4 Compatibility](03.4-Compatibility) — What minder-data-provider supports, and how to know if your project meets the requirements.
4. **[4 Providers](04-Providers)**
   1. [4.1 Provider Catalog](04.1-Catalog)
   2. [4.2 Custom provider authoring guide](04.2-Custom) — Minder's promise is that you can integrate any SDK — known or unknown to us — with a few configurations. This document is what makes that promise concrete: a...
   3. [4.3 Provider certification](04.3-Certification) — This document defines what a provider package (a Supabase, Stripe, Firebase, … adapter for Minder) must ship to be certified, and how to check it automatically.
5. **[5 API Reference](05-Api-Reference)**
   1. [5.1 API Reference](05.1-Api-Reference) — Complete API documentation for Minder Data Provider 2.2.0.
6. **[6 Quality & Security](06-Quality-Security)**
   1. [6.1 Performance Guide](06.1-Performance-Guide) — Comprehensive guide to optimizing your application with Minder Data Provider 2.2.0.
   2. [6.2 Benchmarks](06.2-Benchmarks) — TL;DR: minder() adds no measurable overhead beyond noise. On localhost the difference between minder() and calling fetch/axios directly is single-digit micro...
   3. [6.3 Security Guide](06.3-Security-Guide)
   4. [6.4 Accessibility Guide](06.4-Accessibility) — This document outlines the accessibility features in Minder Data Provider and best practices for building accessible applications.
   5. [6.5 Support Matrix](06.5-Support-Matrix) — 2026-07-19 fix-branch update (fix/mdpd-workspace-findings, local only): the MDPD demo workspace (../minder-data-provider-demo) produced runnable example apps...
7. **[7 Migrations](07-Migrations)**
   1. [7.1 Migration Guide](07.1-Migration-Guide) — Where the "v3.0" changes actually live (updated 2026-08-16): the v3.0 train (Redux removal, as const enums, sideEffects: false, detectMethod re-contract, ide...
   2. [7.2 Storage Migration (Cookies)](07.2-Migration-Storage)
8. **[8 Project](08-Project)**
   1. [8.1 Product Brief](08.1-Brief) — Status labels used throughout: [Confirmed] verified by code/tests/audits · [Inferred] reasonable but needs validation · [Proposed] future direction · [Unknow...
   2. [8.2 Roadmap](08.2-Roadmap) — Principle: do not build providers on a defective foundation. M0 pays down the verified defects first; provider work starts only when M0's gates pass. Archite...
   3. [8.3 Project Status](08.3-Status) — RELEASE UPDATE (2026-09-04, supersedes the "CURRENT STATE" and "Open blockers" entries below on the two items it names). minder-data-provider@2.2.0 has been...
   4. [8.4 Ecosystem Matrix](08.4-Ecosystem-Matrix) — MDP's stance on adjacent technologies. Evidence-based (Confirmed = from code/package.json). MDP is a library — a UI→backend data layer — not a hosted service...
   5. [8.5 Release Notes 2.0.3](08.5-Release-Notes-2.0.3)
   6. [8.6 Upgrade Guide 2.0.3](08.6-Upgrade-Guide-2.0.3)
   7. [8.7 Release 2.0.3 Summary](08.7-Release-2.0.3-Complete) — Date: November 12, 2025 Status: 🟢 STABLE - PRODUCTION READY Version: 2.0.3

* * *

**Quick links:** [Install](01.1-Usage-Guide) · [Quick start](01.1-Usage-Guide) · [API](05.1-Api-Reference) · [Providers](04.1-Catalog)

* * *

<sub>minder-data-provider documentation · © 2026 Keyur Patel · MIT — built from docs/, do not edit the wiki directly</sub>
