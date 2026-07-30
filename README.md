# blAIne

**blAIne** is the central home for my original technology designs, project architecture, engineering decisions, and development standards.

The work collected here explores the intersection of artificial intelligence, game systems, private-server infrastructure, automation, creative tools, and locally operated technology. Individual projects may have their own source-code repositories, while this repository documents how those projects relate to one another and preserves the original thinking behind them.

## Current Project Areas

### AzerothCore Ecosystem

A customized AzerothCore development environment supporting multiple purpose-built World of Warcraft realms, original server modules, client addons, shared infrastructure, and management tools.

Current work includes:

* Multi-realm development and deployment architecture
* Original gameplay systems
* The **blAIne-compAInion** companion project
* Companion server modules and client controls
* Realm management and monitoring
* Shared authentication with realm-local characters
* Controlled character cloning between compatible realms
* An original long-term “Ultimate” realm design

### Private Server Management

A general management platform intended to operate more than AzerothCore alone.

The long-term objective is to provide one control system for installing, configuring, starting, stopping, monitoring, updating, and maintaining privately hosted game servers and other self-hosted applications.

### Engineering RAG

A locally operated engineering knowledge system designed to retrieve reliable technical information from curated official documentation, trusted community resources, and internal project records.

The initial pilot focuses on AzerothCore and its supporting technologies.

## Development Principles

* Original requirements and architecture are preserved as source-of-truth project assets.
* Generated implementations must remain traceable to their governing designs.
* Runtime installations are kept separate from authoritative development material.
* Reproducible builds, deployments, caches, and downloaded dependencies are not treated as irreplaceable source material.
* Upstream and third-party projects are dependencies or references, not original blAIne work.
* Custom projects should have clear ownership, provenance, documentation, and recovery paths.
* Private information, credentials, personal data, and machine-specific secrets must never be committed.

## Repository Organization

This repository serves as the project index and governance home for the wider blAIne workspace.

Individual projects may remain in separate Git repositories when they have independent source code, release history, dependencies, or development lifecycles. Local directory nesting beneath the `blAIne` workspace does not require combining every project into one Git repository.

## Project Status

blAIne is under active development. Its organization, documentation, and project boundaries will continue to evolve as existing work is audited and consolidated into authoritative locations.

## Ownership

Unless otherwise noted, original designs and project materials are created and maintained by Blaine Smith.

Third-party software remains subject to its original ownership and licensing terms.
