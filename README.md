> Himanshu Kumari (itsbutterflygirl) — Ethical Hacker & Cybersecurity Researcher focused on WordPress/WooCommerce plugin security and responsible disclosure. 1 published vendor credit, 2 pending release proof.
> Portfolio: https://itsbutterflygirl.github.io/ · Profile: https://itsbutterflygirl.github.io/himanshu-kumari.html · Credits: https://itsbutterflygirl.github.io/credits.html

<!--
  Himanshu Kumari (@itsbutterflygirl) — GitHub profile README
  Structure mirrors bhai's README (style/layout only); every claim is Himanshu's own.
  Local preview only — publish to itsbutterflygirl/itsbutterflygirl README.md after owner approval.
  HERO BANNER PLACEHOLDER: design a dark/black banner with red #ff2916 accent +
  butterfly mark, save as hero-banner.png next to this README in the profile repo,
  then uncomment the img line below. BUILDER PASS PLACEHOLDER: same for builder-pass.png.
-->

<!-- <img src="hero-banner.png" alt="BUTTERFLY — Security Researcher & Bug Bounty Hunter" width="100%"/> -->

<img src="https://github.com/itsbutterflygirl.png" alt="Himanshu Kumari" width="90" align="left"/>

### HIMANSHU KUMARI

**Ethical Hacker & Cybersecurity Researcher — WordPress / WooCommerce Plugin Security**

I am Himanshu Kumari (itsbutterflygirl), an ethical hacker and cybersecurity researcher. I hunt WordPress and WooCommerce plugin flaws — payment bypasses, checkout manipulation, unauthenticated uploads, missing authorization checks. Every finding is reproduced in my own local lab first, dedupe-checked against public records, then reported privately with the exact trace and a clear fix — and retested when the patch ships. Authorized testing only.

**Checkable results:** 1 published vendor changelog credit naming Himanshu Kumari ([WP Travel Engine 6.9.5, official proof](https://plugins.svn.wordpress.org/wp-travel-engine/tags/6.9.5/changelog.txt)) · 2 vendor-confirmed credits pending release proof (Zorem, WebToffee) · 4 flagship open-source security projects · 7 public repositories · 13 gate-passed candidates from the latest audit sweep.

🌐 [Portfolio](https://itsbutterflygirl.github.io) · 🏆 [Credits & Registrations](https://itsbutterflygirl.github.io/credits.html) · ⭐ [Leave a Review](https://github.com/itsbutterflygirl/itsbutterflygirl/issues/1) · ✉️ [himanshukumari8920@gmail.com](mailto:himanshukumari8920@gmail.com)

> **Open to opportunities** — plugin security reviews, patch retests, and responsible-disclosure collaboration. Scope agreed in writing before any testing starts; nothing outside that scope is touched.

![WordPress](https://img.shields.io/badge/WordPress-08080A?style=for-the-badge&logo=wordpress&logoColor=FF2916) ![WooCommerce](https://img.shields.io/badge/WooCommerce-08080A?style=for-the-badge&logo=woocommerce&logoColor=FF2916) ![Payment Security](https://img.shields.io/badge/Payment_Security-08080A?style=for-the-badge&logoColor=FF2916) ![Python](https://img.shields.io/badge/Python-08080A?style=for-the-badge&logo=python&logoColor=FF2916) ![PHP](https://img.shields.io/badge/PHP-08080A?style=for-the-badge&logo=php&logoColor=FF2916) ![Linux](https://img.shields.io/badge/Linux-08080A?style=for-the-badge&logo=linux&logoColor=FF2916) ![Terminal](https://img.shields.io/badge/Terminal-08080A?style=for-the-badge&logo=gnubash&logoColor=FF2916) ![GitHub](https://img.shields.io/badge/GitHub-08080A?style=for-the-badge&logo=github&logoColor=FF2916)

## SECURITY REVIEW — WORK WITH ME

Need a security review of your WordPress plugin or WooCommerce store? I test manually, verify every finding myself in a local lab, and report it privately with proof, impact and a clear fix — then retest after you patch. Testing only within an agreed, authorised scope; no automated attacks, no client data touched.

| Engagement | Scope | What you get |
|---|---|---|
| **Patch retest** | One shipped fix | The original trace re-run against the patched build, honest verdict |
| **Plugin security review** | One plugin / store | Entry-point mapping, payment & authorization checks, private report with exact traces and fixes |
| **Disclosure support** | Ongoing | Private reporting, dedupe checks and retests as fixes land |

No published price list — tell me your scope and I will quote honestly. **Book a review:** [Portfolio](https://itsbutterflygirl.github.io) · [Email](mailto:himanshukumari8920@gmail.com)

**Vendor reviews:** reviews collect in the open on [GitHub issue #1](https://github.com/itsbutterflygirl/itsbutterflygirl/issues/1). **Worked with me?** [Leave a review](https://github.com/itsbutterflygirl/itsbutterflygirl/issues/1) — a short comment there helps others decide. No fake reviews, ever.

<!-- <img src="builder-pass.png" alt="BUILDER PASS — Himanshu Kumari, @itsbutterflygirl, Ethical Hacker & Security Researcher" width="100%"/> -->

```text
┌──────────────────────────────────────────────────────────────┐
│  🦋  BUILDER PASS                                            │
│                                                              │
│  NAME    Himanshu Kumari                                     │
│  HANDLE  @itsbutterflygirl                                   │
│  ROLE    Ethical Hacker / Security Researcher                │
│  FOCUS   WordPress · WooCommerce · Payment Logic             │
│  RULE    Authorized testing only · Local lab first           │
│  MOTTO   Proof, not promises.                                │
└──────────────────────────────────────────────────────────────┘
```

---

## FLAGSHIP FOUR — START HERE

The four builds my own disclosure workflow runs on:

- **[wp-plugin-security-auditor](https://github.com/itsbutterflygirl/wp-plugin-security-auditor) — static analysis.** Maps AJAX / admin-post / REST entry points, taint-tracks request data, and reports severity, CWE, file:line proof and a fix per finding.
- **[wp-plugin-dedupe-helper](https://github.com/itsbutterflygirl/wp-plugin-dedupe-helper) — dedupe before you report.** wordpress.org version, changelog and known-CVE matching with a clear verdict. Stale version means kill or retest.
- **[disclosure-log-tracker](https://github.com/itsbutterflygirl/disclosure-log-tracker) — disclosure tracking.** Credit and payment tracked separately, because they are different outcomes. CLI with JSON storage and markdown export.
- **[security-header-checker](https://github.com/itsbutterflygirl/security-header-checker) — hardening.** Checks HTTP security headers of your own or lab site and prints a concrete fix per missing header.

---

## START HERE

**What I do** — WordPress/WooCommerce plugin security: payment bypass, checkout manipulation, unauthenticated upload, IDOR / missing authorization, stored XSS — plus the open-source tools that come out of that work.

**Strongest proof — all of it checkable:**
- A published vendor changelog credit: [WP Travel Engine 6.9.5](https://plugins.svn.wordpress.org/wp-travel-engine/tags/6.9.5/changelog.txt) — *"Enforced the selected payment gateway so a booking cannot be placed through an unavailable one. Reported by Himanshu Kumari."*
- Two vendor-confirmed credits honestly labelled pending until release proof exists (Zorem, WebToffee — see [Recognition](#04--recognition--credits))
- Government registrations listed separately and never counted as credits

**Three doors in:**
- **Security tools** — the flagship four above
- **Credits** — [itsbutterflygirl.github.io/credits.html](https://itsbutterflygirl.github.io/credits.html): published proof, pending labels, registrations separate
- **Work with me** — plugin review / patch retest, written scope first

## FOR RECRUITERS — 30-SECOND SCAN

| | |
|---|---|
| **Role** | Ethical Hacker / Cybersecurity Researcher — WordPress & WooCommerce plugin security |
| **Domains** | Payment bypass · checkout manipulation · IDOR / broken access control · unauthenticated upload · stored XSS |
| **Proof** | 1 published changelog credit (WP Travel Engine 6.9.5, linked above) · 2 vendor-confirmed pending · 3 government registrations separate |
| **Open source** | 4 flagship Python CLIs · 7 public repositories |
| **Links** | [Portfolio](https://itsbutterflygirl.github.io) · [Credits](https://itsbutterflygirl.github.io/credits.html) · [Leave a review](https://github.com/itsbutterflygirl/itsbutterflygirl/issues/1) |

## REPOSITORY GUIDE — WHAT TO LOOK AT FIRST

**Flagships:** [wp-plugin-security-auditor](https://github.com/itsbutterflygirl/wp-plugin-security-auditor) · [wp-plugin-dedupe-helper](https://github.com/itsbutterflygirl/wp-plugin-dedupe-helper) · [disclosure-log-tracker](https://github.com/itsbutterflygirl/disclosure-log-tracker) · [security-header-checker](https://github.com/itsbutterflygirl/security-header-checker) — each exists because a real disclosure round needed it.

**Supporting:** [security-learning-notes](https://github.com/itsbutterflygirl/security-learning-notes) (research notes) · [itsbutterflygirl.github.io](https://github.com/itsbutterflygirl/itsbutterflygirl.github.io) (this portfolio) · [itsbutterflygirl](https://github.com/itsbutterflygirl/itsbutterflygirl) (profile + review page).

**Evaluate my work in 5 minutes:** open any flagship → read what problem it solves → check the tests → then click the published-credit proof link above. Everything claimed here is checkable.

---

### 01 / FROM THOUGHT TO THING

```
$ hunt()

scope → read → test → report → retest
```

**THINK** — Read the code. Map the trust boundaries. Find where a check is missing.
**EXECUTE** — Reproduce it in my own local lab, with negative controls.
**BUILD** — Report privately with file:line proof and a concrete fix.
**RETEST** — When the patch ships, verify the fix and say so honestly.

- Payment & checkout flaws
- IDOR & broken access control
- Unauthenticated upload
- Missing capability & nonce checks

### 02 / THE RULES I HUNT BY

1. **Local lab first** — no finding is reported from a guess.
2. **Dedupe before sending** — if it's already public, it isn't mine to claim.
3. **Honest labels** — pending stays pending, registration stays registration.

**BELIEF** — Proof, not promises: if it isn't reproduced and checkable, it isn't claimed.

---

## 03 / MY ONLINE ROOM

**Languages & tools**

![Python](https://img.shields.io/badge/Python-08080A?style=for-the-badge&logo=python&logoColor=FF2916) ![PHP](https://img.shields.io/badge/PHP-08080A?style=for-the-badge&logo=php&logoColor=FF2916) ![HTML5](https://img.shields.io/badge/HTML5-08080A?style=for-the-badge&logo=html5&logoColor=FF2916) ![CSS3](https://img.shields.io/badge/CSS3-08080A?style=for-the-badge&logo=css3&logoColor=FF2916) ![JavaScript](https://img.shields.io/badge/JavaScript-08080A?style=for-the-badge&logo=javascript&logoColor=FF2916)

**Platform & runtime**

![WordPress](https://img.shields.io/badge/WordPress-08080A?style=for-the-badge&logo=wordpress&logoColor=FF2916) ![WooCommerce](https://img.shields.io/badge/WooCommerce-08080A?style=for-the-badge&logo=woocommerce&logoColor=FF2916) ![Linux](https://img.shields.io/badge/Linux-08080A?style=for-the-badge&logo=linux&logoColor=FF2916) ![Git](https://img.shields.io/badge/Git-08080A?style=for-the-badge&logo=git&logoColor=FF2916) ![Terminal](https://img.shields.io/badge/Terminal-08080A?style=for-the-badge&logo=gnubash&logoColor=FF2916)

**Craft**

![Responsible Disclosure](https://img.shields.io/badge/Responsible_Disclosure-08080A?style=for-the-badge&logoColor=FF2916) ![Local Lab](https://img.shields.io/badge/Local_Lab_Testing-08080A?style=for-the-badge&logoColor=FF2916) ![Static Analysis](https://img.shields.io/badge/Static_Analysis-08080A?style=for-the-badge&logoColor=FF2916) ![Patch Retesting](https://img.shields.io/badge/Patch_Retesting-08080A?style=for-the-badge&logoColor=FF2916)

---

## FLAGSHIP WORK

These flagship builds carry the portfolio. Each one exists because my own disclosure workflow kept hitting the same problem.

| Project | The problem it solves |
| --- | --- |
| [wp-plugin-security-auditor](https://github.com/itsbutterflygirl/wp-plugin-security-auditor) | Plugin audits start with "where can request data enter?" — this maps AJAX / admin-post / REST entry points, taint-tracks the data, and reports severity, CWE, file:line proof and a fix per finding. |
| [wp-plugin-dedupe-helper](https://github.com/itsbutterflygirl/wp-plugin-dedupe-helper) | Reporting an already-public bug wastes everyone's time — wordpress.org version, changelog and known-CVE matching gives a clear verdict before anything is sent. |
| [disclosure-log-tracker](https://github.com/itsbutterflygirl/disclosure-log-tracker) | Credit and payment are different outcomes and get confused constantly — this log tracks them separately, with JSON storage and markdown export. |
| [security-header-checker](https://github.com/itsbutterflygirl/security-header-checker) | Missing security headers are easy to miss and easy to fix — checks your own or lab site and prints a concrete fix per missing header. |

**How the toolkit fits together** — audit the plugin → dedupe the finding → track the disclosure → harden what's yours. One pipeline, same discipline my vendor reports follow.

---

## 04 / RECOGNITION — CREDITS

### 🏆 Published

| Vendor | Credit | Proof |
| --- | --- | --- |
| **WP Travel Engine** | 6.9.5 (29 Dec 2026) — *"Enforced the selected payment gateway so a booking cannot be placed through an unavailable one. Reported by Himanshu Kumari."* | [Official changelog](https://plugins.svn.wordpress.org/wp-travel-engine/tags/6.9.5/changelog.txt) |

### ⏳ Vendor-confirmed, release proof pending

| Vendor | Status |
| --- | --- |
| **Zorem — Advanced Local Pickup Pro** | Validated by vendor (29 Dec 2026); fix + credit confirmed for next release. Not published yet. |
| **WebToffee — Smart Coupons for WooCommerce** | Confirmed by vendor (30 Dec 2026); fix completed for upcoming 2.3.5, changelog credit promised on release. Not published yet. |

### 📋 Registrations & acknowledgements (separate — not credits)

- **South Australia Watch Desk** — acknowledgement received, registration only.
- **CERT-In — Census of India** — registration only, no credit issued.
- **CERT-In — DGFT** — registration only, no credit issued.

Full list with honest labels: **[itsbutterflygirl.github.io/credits.html](https://itsbutterflygirl.github.io/credits.html)**

**CORE CRAFT**

```
WordPress plugin audit      ████████████████████
Payment & checkout logic    ████████████████████
IDOR & access control       ████████████████████
Responsible reporting       ████████████████████
```

*Bars mark focus areas, not scores.*

---

## GITHUB AT A GLANCE

| 1 | 2 | 4 | 7 |
| --- | --- | --- | --- |
| **PUBLISHED CREDIT** — official proof linked | **PENDING CREDITS** — vendor-confirmed | **FLAGSHIP PROJECTS** | **PUBLIC REPOSITORIES** |

13 gate-passed candidates from the latest audit sweep — no padding, duplicates killed. Pending means pending: a credit is only claimed as published when the official changelog shows the name.

<img src="https://github-readme-stats.vercel.app/api?username=itsbutterflygirl&show_icons=true&bg_color=08080A&title_color=FF2916&text_color=C9C9CF&icon_color=FF2916&ring_color=FF2916&border_color=2A2A30" alt="GitHub stats for @itsbutterflygirl"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=itsbutterflygirl&layout=compact&bg_color=08080A&title_color=FF2916&text_color=C9C9CF&border_color=2A2A30" alt="Top languages for @itsbutterflygirl"/>

<img src="https://streak-stats.demolab.com/?user=itsbutterflygirl&background=08080A&stroke=2A2A30&ring=FF2916&fire=FF2916&currStreakNum=F2F1EF&sideNums=F2F1EF&currStreakLabel=FF2916&sideLabels=C9C9CF&dates=A9A9B0" alt="GitHub streak stats for @itsbutterflygirl"/>

---

## LET'S CONNECT.

### BUILD SOMETHING GREAT.

|  |  |
| --- | --- |
| 🌐 Website | [itsbutterflygirl.github.io](https://itsbutterflygirl.github.io) |
| 🏆 Credits | [itsbutterflygirl.github.io/credits.html](https://itsbutterflygirl.github.io/credits.html) |
| ✉️ Email | himanshukumari8920@gmail.com |
| 💻 GitHub | [@itsbutterflygirl](https://github.com/itsbutterflygirl) |
| ⭐ Reviews | [Leave a review](https://github.com/itsbutterflygirl/itsbutterflygirl/issues/1) |

*Proof, not promises.* 🦋
