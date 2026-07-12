<p align="center">
  <img src="https://raw.githubusercontent.com/COS301-SE-2026/Timesheets-AI/main/assets/images/logo-light.png#gh-light-mode-only" width="180" alt="Momently"/>
 

<p align="center"><strong>Every moment counts.</strong></p>

## Overview
Momently doesn't just track hours, it analyses them. The AI Insights module is a set of five features that turn raw time entries and task data into things a manager or team member can actually act on: how much effort is going where, what looks off, and what needs a conversation.

This runs as its own microservice (`ai-service`), separate from the Spring Boot backend, built in Python with FastAPI. It talks directly to the same shared Postgres database the backend uses, and writes every result to a single table, `ai_insights`, so all five features have one consistent home regardless of what generated them.

