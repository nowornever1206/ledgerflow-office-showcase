# LedgerFlow Office

A web app for Vietnamese accounting offices to prepare, review and export financial statements and tax returns for their clients.

This repository is an overview. Source code: [nowornever1206/ledgerflow-office-source](https://github.com/nowornever1206/ledgerflow-office-source).

**[Open the public demo](https://ledgerflow-thue.vercel.app)** (synthetic data only, draft rule sets: not for real filings)

## Screenshots

| Cover | Statement preview (synthetic data) |
| --- | --- |
| <img src="docs/cover.jpg" width="420" alt="LedgerFlow cover page"> | <img src="docs/statement.png" width="300" alt="Preview of a financial position statement"> |

## Engineering

- Each firm's data is isolated with PostgreSQL row-level security
- Field-level encryption for sensitive values
- Submitted filings are locked
- Tax calculations are deterministic code with unit and integration tests

## Stack

Next.js · TypeScript · PostgreSQL · Better Auth
