# Bale-EMS (Khoob Yar)

**Clinician-reviewed SOAP drafts from dictation.**

[English](README.md) · [فارسی](README.fa.md)

![Status](https://img.shields.io/badge/status-in%20build-0969da?style=flat-square) ![Core](https://img.shields.io/badge/core-private-57606a?style=flat-square) ![Evidence](https://img.shields.io/badge/evidence-dated%202026--12--25-1a7f37?style=flat-square)



> This is a public showcase. The product core is private; no operational
> code, keys or user data are published here. Status figures below are
> read from the private repository and dated 2026-12-25, so the work can be
> judged on evidence rather than claims.

## The problem

Clinical documentation eats the visit. Dictation exists, but turning it into a structured SOAP note still lands on the clinician after hours.

## Who it serves

Clinicians who want a draft they review and own — never an autonomous note. Built for development and synthetic evaluation first.

## Design

- Text or audio dictation in, structured SOAP draft out.
- The clinician reviews and signs; the system drafts, it does not decide.
- Messenger-native delivery where clinicians already work.
- Identity, idempotency and session limits are named open problems, not hidden ones.

## Architecture, at showcase level

Python service with a web review surface. This showcase publishes no clinical data, prompts, code or keys; evaluation is synthetic.

## Honest status — 2026-12-25

| Evidence | Figure |
| --- | --- |
| Automated tests passed (2026-10-26) | **108 + 3 subtests** |
| Merged pull requests | **17** |
| Repository created | **2026-09-07** |
| Production clinical use | **Not claimed** |

Production deployment, live clinical workflow and regulatory compliance have not been verified and are not claimed.

## Why a private core with a public showcase

The users' data is a trust and the core is the asset. This page shows the
problem, the design and the dated evidence — enough for an employer or
partner to judge the work, nothing an imitator can lift.
