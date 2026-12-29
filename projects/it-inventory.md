# IT Equipment Inventory System

**Case study** · Grupo TERSA · In production since December 2026 · [En español](#en-español)

A web system that replaced an Excel inventory of about 1,500 computers and devices. I designed, built and deployed it during my internship. The code is private because it belongs to a company system.

**Stack:** React 19, TypeScript, Tailwind CSS, TanStack Query · PostgreSQL, Supabase (Auth, Row Level Security, Edge Functions) · Python · Docker, Caddy, AWS EC2

## The problem

The IT team tracked devices in a spreadsheet. It had no reliable history, custody letters were written by hand, and about a third of the devices were listed as "not located".

## What it does

- Records each device's status, location and holder, with a full history of changes.
- Guides handovers and returns, and prints custody letters and QR labels.
- Opens a device's record by scanning its QR label with a phone, for physical stock checks.
- Gives administrators full access and other areas read-only access.

## Architecture

```mermaid
flowchart LR
  APP["React + TypeScript app"] -- HTTPS --> PROXY["Caddy"]
  PROXY --> API["Supabase API and Auth"]
  PROXY --> FN["Edge Functions"]
  API --> DB[("PostgreSQL<br/>rules, permissions, audit log")]
  FN --> API
  XLS["Legacy Excel files"] -- "Python: clean and reconcile" --> DB
```

## Key decisions

**Business rules live in the database.** Triggers, functions and constraints control status changes, handovers and document numbers. The interface guides the user, but PostgreSQL has the final say. Two people can't hand out the same device at the same time.

**Permissions are enforced per row.** Row Level Security blocks a read-only user from writing, even when calling the API directly.

**The migration can be checked.** Python scripts normalize job titles, locations and models, report what doesn't match, and reconcile the result against the original file.

## Quality

- 395 unit and component tests (Vitest, Testing Library).
- SQL tests for the business rules, run in CI on the same PostgreSQL version as production.
- End-to-end and WCAG 2.2 AA accessibility tests (Playwright, axe-core).
- Built with AI-assisted development. Every change goes through a pull request and continuous integration.

## In progress

An assistant that answers questions about the inventory in plain Spanish. The model never queries the database directly: it can only request approved queries, and names and serial numbers are hidden from it. It is in a pilot, not in production.

---

## En español

Sistema web que sustituyó un inventario en Excel de unos 1,500 equipos de cómputo. Lo diseñé, desarrollé y puse en producción durante mis prácticas en Grupo TERSA. El código es privado porque es un sistema de la empresa.

- **Problema:** no había historial confiable, las cartas custodia se hacían a mano y cerca de un tercio de los equipos figuraba como «No localizado».
- **Solución:** registro del estado, la ubicación y el responsable de cada equipo, con historial, cartas custodia, etiquetas QR y consulta desde el celular.
- **Reglas en la base de datos:** PostgreSQL controla los cambios de estado, las entregas y los folios. Dos personas no pueden entregar el mismo equipo a la vez.
- **Permisos por fila:** un usuario de consulta no puede escribir, aunque llame directamente a la API.
- **Migración:** scripts de Python normalizan los datos, reportan lo que no coincide y concilian el resultado con el archivo original.
- **Calidad:** 395 pruebas unitarias y de componentes, además de pruebas SQL, de punta a punta y de accesibilidad. Usé desarrollo asistido por IA y validé los cambios con pull requests e integración continua.
- **En piloto:** un asistente que responde preguntas sobre el inventario. Aún no está en producción.
