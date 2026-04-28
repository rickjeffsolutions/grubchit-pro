# GrubChit Pro
> Finally built the correctional facility food service SaaS nobody asked for but every county jail desperately needs.

GrubChit Pro manages inmate meal accounts, dietary restriction compliance, and kitchen inventory across correctional facilities with zero spreadsheets. It enforces religious meal accommodations, tracks caloric requirements per custody level, and flags budget overruns before the kitchen supervisor even notices. This is the unglamorous enterprise software that quietly runs the world.

## Features
- Full inmate meal account lifecycle management with custody-level meal plan enforcement
- Dietary restriction engine covers 47 distinct accommodation profiles including religious, medical, and court-ordered requirements
- Real-time kitchen inventory sync via JailBridge API integration
- Automated budget overage alerts with per-facility threshold configuration. Before the paperwork starts.
- Caloric compliance reporting exportable to county audit formats in one click

## Supported Integrations
Tyler Technologies, JailBridge, Aramark FoodService API, Sysco B2B Connect, CorrectCare Solutions, NutriTrack Pro, VaultBase, Salesforce Government Cloud, CivicCore, PantrySync, NeuroLedger, Microsoft Azure AD

## Architecture

GrubChit Pro runs as a suite of loosely coupled microservices deployed on Azure, with each facility operating as an isolated tenant behind a shared API gateway. Core transactional data — meal ledgers, account balances, budget cycles — lives in MongoDB, which handles the write volume across concurrent kitchen terminals without breaking a sweat. Session state and real-time inventory counters are persisted in Redis, giving the system a reliable long-term record that survives restarts. The frontend is a dense, no-nonsense React dashboard built for people who do not have time to learn software.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.