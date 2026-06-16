# Companies & Trusts — Reference & Data-Capture Proposal

A single-file, self-contained web page that compares how **companies** and
**trusts** are identified and regulated across six jurisdictions, and sets out a
**proposed set of trust data-capture fields** for our practice-management app.

It's intended to be shared with portfolio companies for their **opinions and
validation** — particularly on the data-capture section.

**File:** `companies-vs-trusts.html` · **Status:** Draft for review ·
**Data current as of:** June 2026

---

## What's on the page

| Section | What it shows |
|---|---|
| **Hero** | The core idea — a company is a legal *person*, a trust is a *relationship* — with quick-jump navigation |
| **Comparison** | A toggle between **Companies** and **Trusts**, each a feature-by-jurisdiction matrix (SG · US · AU · UK · HK · NZ) |
| **Jurisdiction dossier** | Six cards summarising the company vehicle, the trust position, and the identifiers each carries |
| **Data capture** | The proposed trust fields, in ten grouped tables, marked Core / Conditional / Optional — the part we want feedback on |
| **What it reveals** | Two takeaways: companies converge; trusts split on how visible they are to the state |

On the **Trusts** view, the *Government ID number* row carries a likelihood badge:

- **Definite** (green) — the trust will essentially always have an ID (UK: a TRS reference).
- **Maybe** (amber) — depends on trust type / activity (US, Australia, New Zealand).
- **Rarely** (grey) — only in special cases (Singapore, Hong Kong).

---

## How to view it

It's a normal HTML file — no install, no build step.

- **Locally:** double-click the file, or open it in any modern browser.
- **Offline:** works offline; only the web fonts are fetched online and fall back
  gracefully to system fonts if there's no connection.

## How to share it

Because it's a single static file, you can:

- **Send the file** directly (email / Slack / shared drive) — it opens standalone.
- **Host it** on any static host for a shareable link: Netlify drop, GitHub Pages,
  Vercel, an S3 bucket, or an internal intranet path. Just upload the one file.

> **Feedback note:** the page has no built-in feedback form (it's a static file
> with no backend). Collect reviewer comments through whatever channel you choose
> — e.g. a shared Notion page, a doc, or email — and add a line on the page
> pointing reviewers there before you circulate it.

---

## Editing the content

All content lives in plain data structures inside the `<script>` block at the
bottom of the file — edit these and refresh; no tooling required.

| To change… | Edit this array |
|---|---|
| Jurisdictions (codes, names, company form) | `J` |
| The **Companies** comparison rows | `COMPANIES` |
| The **Trusts** comparison rows (incl. Government-ID badges) | `TRUSTS` |
| The dossier cards | `DETAILS` |
| The **Data capture** field groups | `GROUPS` |

Notes on the data shapes:

- A matrix cell can be a plain string, a `{pill:'…'}` (monospace chip), a
  `{public:true, t:'…'}` (adds a "(public)" tag), or — only on the Government-ID
  row — a `{like:'definite'|'maybe'|'rare', t:'…'}` (renders the likelihood badge).
- Each `GROUPS` entry is `{ id, title, note?, fields:[ [field, requirement, notes], … ] }`,
  where `requirement` is one of the `R.core` / `R.cond` / `R.opt` badges.

---

## Technical notes

- **Stack:** plain HTML + CSS + vanilla JavaScript. No frameworks, no build, no
  dependencies to install.
- **Fonts:** Spectral, Inter, and JetBrains Mono, loaded from Google Fonts.
- **No storage / no backend:** nothing is saved or transmitted; the page is
  read-only reference content.
- **Responsive:** wide comparison tables scroll horizontally on small screens with
  a sticky first column; the dossier and field groups reflow to one column.
- **Accessibility:** keyboard-focusable toggle, `aria-pressed` states, and
  `prefers-reduced-motion` support.

---

## Scope & disclaimer

- The **company** rows reflect the standard private company limited by shares;
  rules differ for public, listed, guarantee, and other structures.
- Among trusts, the Singapore **registered business trust** is treated as out of
  scope (it behaves like a company); ordinary trading and unit trusts remain in
  scope.
- Beneficial-ownership, identity-verification, and trust-disclosure regimes are
  **changing quickly** in several jurisdictions — treat the data-capture fields as
  a proposal for discussion, not a compliance specification.
- **General information as of June 2026; not legal or tax advice.** Confirm
  specifics with a qualified adviser in the relevant jurisdiction.
