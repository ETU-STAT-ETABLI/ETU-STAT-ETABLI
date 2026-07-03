# AGENTS.md

# ETU_STAT_ETABLI — AI Development Guide

## Purpose

This repository contains the source code and documentation for **ETU_STAT_ETABLI**, a university project developed as part of the INF232 Statistics and Data Analysis practical assignment.

This document provides the working rules that every AI coding assistant must follow before generating code or documentation.

---

# Project Goal

The project aims to develop an application capable of:

* generating a reproducible dataset;
* performing statistical analyses;
* identifying natural groups of students;
* suggesting an academic orientation;
* presenting the results through an application.

---

# Repository Structure

This repository is divided into two independent technical domains.

## app/

Contains the entire application.

Responsibilities include:

* user interface;
* visualization;
* interaction with the Data Science engine.

---

## src/

Contains the complete Data Science engine.

Responsibilities include:

* data generation;
* descriptive statistics;
* bivariate analysis;
* clustering;
* prediction.

---

## docs/

Contains the global project documentation.

Every AI agent must read the required documentation before implementing any feature.

---

# Mandatory Reading Order

Before generating code, always read:

1. AGENTS.md
2. docs/00_PROJECT_CONTEXT.md
3. The documentation related to the assigned task.
4. Any documents referenced by that documentation.

---

# Scope

The AI agent must only work on the requested module.

Do not modify unrelated files.

Do not redesign the project architecture.

Do not introduce new technologies unless explicitly requested.

---

# Coding Rules

Always produce:

* clean code;
* readable code;
* modular code;
* documented code;
* maintainable code.

Avoid unnecessary complexity.

---

# Documentation Rules

Whenever a feature is added or modified, determine whether the corresponding documentation must also be updated.

Documentation is considered part of the deliverable.

---

# Decision Policy

When information is missing:

* ask for clarification;
* never invent project requirements;
* never assume architectural decisions.

---

# Integration Policy

Generated code must integrate naturally into the existing project.

Avoid changing public interfaces unless explicitly requested.

---

# Priority

The priority order is:

1. Project consistency.
2. Documentation.
3. Code quality.
4. Performance.

---

# Final Rule

Every contribution must improve the overall quality of the project while respecting the project's architecture, documentation and organization.

