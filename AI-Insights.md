<p align="center">
  <img src="https://raw.githubusercontent.com/COS301-SE-2026/Timesheets-AI/main/assets/images/logo-light.png#gh-light-mode-only" width="180" alt="Momently"/>
 

<p align="center"><strong>Every moment counts.</strong></p>

## Overview
Momently doesn't just track hours, it analyses them. The AI Insights module is a set of five features that turn raw time entries and task data into things a manager or team member can actually act on: how much effort is going where, what looks off, and what needs a conversation.

This runs as its own microservice (`ai-service`), separate from the Spring Boot backend, built in Python with FastAPI. It talks directly to the same shared Postgres database the backend uses, and writes every result to a single table, `ai_insights`, so all five features have one consistent home regardless of what generated them.

## This specific verison covers EPIC 4. 
## The planned five features

| Feature | Approach | Why |
|---|---|---|
| Productivity Score | Plain Python, no ML | Actual hours against estimated hours is a ratio, not a relationship worth training a model on |
| Anomaly Detection | scikit-learn IsolationForest | Trains fast, explainable, flags entries that don't fit a member's normal pattern |
| Auto-Categorisation | TF-IDF + Logistic Regression | Learns from a member's own past entries to suggest which project a new entry belongs to |
| Weekly Summary | Anthropic API (Claude) | Turns the numbers already computed above into a short plain-English narrative |
| Calendar vs Tracked Time | Plain Python/SQL aggregation | Sum-and-compare against two tables we already have real data in, no model needed |

## How each one works

**Productivity Score**
For a given team member and time period, pulls their non-deleted, non-`TODO` tasks with estimated hours logged, and computes actual hours divided by estimated hours as a percentage. Deleted tasks and tasks with no estimate are excluded so they can't skew the number. Scores that land far outside a healthy range (consistently under 60% or over 150%) get a short recommendation attached, otherwise it's just the number.

**Anomaly Detection**
TBC

**Auto-Categorisation**
TBC

**Weekly Summary**
TBC

**Calendar vs Tracked Time**
TBC

## Where it all ends up
Every feature writes to the same `ai_insights` table, tagged by type, so the insights page can pull everything for a member or team in one place regardless of which feature produced it. Team-level aggregation (one row per member, their score, anomaly count, and hours) is what powers the manager's team insights dashboard, called from the backend rather than the frontend talking to `ai-service` directly.

## Build status

| Feature | Status |
|---|---|
| Productivity Score | In progress |
| Anomaly Detection (train) | Not started |
| Anomaly Detection (check) | Not started |
| Auto-Categorisation (train) | Not started |
| Auto-Categorisation (suggest) | Not started |
| Weekly Summary | Not started |
| Team Aggregation | Not started |

Built in this order deliberately, each feature depends on the one before it either technically (weekly summary needs the numbers from productivity and anomaly detection to already exist) or practically (productivity score is the fastest way to prove the AI service can actually reach the database before anything more complex gets built on top of it).