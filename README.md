# Industrial Energy Intelligence System

A research and engineering software project for collecting, analysing and interpreting industrial energy and production data to support process assessment and operational decision-making.

The initial application will focus on energy use in steam systems within tea-processing industries, with scope to extend to other industrial processes as the framework develops.

## Project Objectives

- Organise industrial energy and production data for engineering analysis.
- Develop calculation methods for assessing steam-system and thermal-energy performance.
- Identify energy-use patterns, operational losses and opportunities for process improvement.
- Produce reproducible analyses, technical reports and visualisations.
- Establish a foundation for integrating trustworthy industrial data from the companion data-management project.

## Initial Technical Scope

The first development stage will concentrate on:

1. **Energy and production data:** defining the data required to relate fuel, steam, electricity and production.
2. **Steam-system assessment:** developing engineering calculations for steam generation, distribution and use.
3. **Performance indicators:** defining transparent indicators that can be calculated from available operational data.
4. **Analysis workflows:** implementing repeatable data-processing, calculation and reporting workflows in Python.
5. **Evaluation:** testing calculations with documented example datasets before using any industrial operational data.

## Development Principles

- Start with industrial engineering requirements, not dashboard features.
- Make calculations explicit, traceable and supported by documented assumptions.
- Preserve raw input data and distinguish measured, calculated, estimated and missing values.
- Do not silently replace missing or invalid operational data.
- Use version control, automated tests and reproducible documentation.
- Clearly distinguish demonstration data from real plant data.

## Technology Direction

The initial implementation is expected to use Python and established scientific-computing tools. Specific libraries and storage technologies will be selected when the requirements justify them.

Potential tools include:

- Python, NumPy and Pandas for computation and data processing.
- SciPy for numerical methods where required.
- CoolProp for thermophysical properties.
- Matplotlib for engineering visualisation.
- Quarto for technical documentation and reports.
- Git and GitHub for version control and collaboration.

These are technology choices under evaluation, not a claim that every component has already been implemented.

## Planned Repository Organisation

The repository structure will evolve as the requirements and implementation become clearer. The intended separation is:

- `src/` — reusable application and engineering-analysis code.
- `tests/` — automated tests for calculations and data handling.
- `data/` — documented example or synthetic datasets; no confidential plant data.
- `docs/` — technical documentation, methods and design decisions.
- `notebooks/` — exploratory analysis and development notebooks.

## Relationship to the Industrial Data Management Project

This project focuses on turning industrial energy and production data into engineering analysis. Its companion project, **Industrial Data Reliability, Integrity & Management**, will address dependable data acquisition, validation, storage, auditability and recovery.

The two projects are intended to integrate through clearly defined data interfaces. This repository will not duplicate the companion project's data-management responsibilities.

## Current Status

**Stage:** Project definition and requirements development.

No production-ready monitoring platform or validated industrial deployment is claimed at this stage. Initial work will establish the use cases, required data, engineering calculations and evaluation approach.

## Research and Documentation

Technical decisions, calculation methods, assumptions, tests and development findings will be documented alongside the implementation. Research outputs will be based on completed work and evaluated results.

---

This project is part of the broader NeksGen Sys engineering R&D direction.