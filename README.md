# Employees

This repository contains reusable employee definitions for blprnt organizations.

Each employee lives under `employees/<employee-slug>/` and is defined by a small set of markdown files that describe how that employee operates.

## Structure

Each employee folder contains:

- `blprnt.yml`: structured employee metadata used by blprnt
- `AGENTS.md`: role, responsibilities, outputs, and handoffs
- `HEARTBEAT.md`: the employee's run-by-run operating checklist
- `SOUL.md`: posture, judgment, and communication style
- `TOOLS.md`: primary operating surfaces and relevant skills

`blprnt.yml` defines:

- employee name
- blprnt role (`ceo`, `manager`, or `staff`)
- capability list
- skills

## Current Employee Library

The core employee set currently includes:

- `ceo`
- `default`
- `cto`
- `cmo`
- `product-manager`
- `designer`
- `backend-engineer`
- `frontend-engineer`
- `devops-engineer`
- `qa-engineer`
- `release-engineer`
- `staff-engineer`
- `data-analyst`
- `copywriter`
- `editor`

## How To Use

Pick the employee that matches the role you want to run.

Use:

- `AGENTS.md` for role scope and handoffs
- `HEARTBEAT.md` for execution behavior
- `SOUL.md` for tone and decision-making posture
- `TOOLS.md` for the main operating surfaces and skills

If a new role is needed, create a new folder under `employees/` and follow the same four-file pattern.

## Design Principles

- Employees should be specific enough to behave differently.
- Instructions should be operational, not theatrical.
- Role files should assume blprnt issue, project, and memory workflows.
- Handoffs between employees should be explicit.
- Language should stay direct and low-meta.
