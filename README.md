# AI Subcontractor Bid Leveler

**Theme:** Revenue-Generating AI Project
**One-liner:** A web tool where general contractors upload 5-15 subcontractor bids (PDFs or email screenshots) and get a normalized, line-item comparison matrix with gap flags in under two minutes.

## Problem

Every GC project requires "bid leveling" — manually reading each sub's proposal, mapping their line items to a common scope, and building a spreadsheet to compare apples to apples. A single trade package with 8 bids takes 3-6 hours. Small and mid-size GCs do this in Excel, by hand, every time. Enterprise estimating software (Procore, Sage) handles it but starts at $600-1200/month and is overkill for firms doing under 20 jobs/year.

## The sketch

User uploads bid PDFs or pastes email text for one trade package. An extraction agent (Claude Haiku with structured output) pulls scope line items, unit prices, exclusions, and allowances from each bid into a normalized schema. A comparison agent maps items across bids using fuzzy matching, flags scope gaps (sub A included bond, sub B did not), and highlights price outliers. Output is a React table the user can export to Excel, with a "missing items" column per bidder. Each project is one trade package; a full project has 8-15 packages, so repeat usage is built in.

## Why now

Claude's structured output and 200k context window make it practical to dump an entire bid PDF (often 8-15 pages of semi-structured text) into a single call and get clean JSON back. Six months ago this required fine-tuning or brittle regex. The extraction quality is now good enough to trust for a first-pass review.

## Demo surface

A side-by-side table: rows are scope line items, columns are bidders. Cells with missing scope are highlighted red. Lowest price per line item is highlighted green. A "total including gaps" column shows adjusted totals when missing items are priced at the median.

## Risks / honest take

Bid formats are wildly inconsistent — a hand-scanned PDF from a small plumbing sub will break the extraction pipeline and that's the majority of real bids. You'll spend more time on PDF preprocessing than on the interesting part. Also, GCs are slow adopters and trust is everything; a single wrong normalization that causes them to miss a $40k exclusion will tank word-of-mouth fast.

## Stack guess

Python (FastAPI), pdfplumber + Claude Haiku for extraction, React + shadcn/ui for comparison table, Stripe for $199/month subscriptions, Supabase for project storage.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-26. Theme: `revenue`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
