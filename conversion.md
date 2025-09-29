# Audio Protocol Wizard Conversion Report

Date: September 28, 2025

## Overview

This document captures the steps taken to refactor the original single-file prototype (`audio-protocol-wizard.html`) into the structured, TypeScript-based web application that now lives under `app/`. The goal of the conversion was to preserve the wizards behaviour while establishing a scalable project architecture that supports modern tooling, static typing, and modular development.

## Baseline

- **Prototype footprint:** All HTML, Tailwind styling, React components, and business logic embedded in a single HTML file executed through the Babel in-browser transpiler.
- **Runtime characteristics:** React v17 and Tailwind were loaded via CDNs; state management relied on local component state; navigation and instrumentation logic were nested within the same file.

## Conversion Steps

1. **Bootstrap a modern toolchain**
   - Scaffolded a new Vite project (`app/`) with React + TypeScript.
   - Added Tailwind/PostCSS configuration (`tailwind.config.cjs`, `postcss.config.cjs`, `src/styles/index.css`).
   - Wired up the application entry point through `main.tsx` and `index.html` for asset mounting.

2. **Define protocol data contracts**
   - Introduced TypeScript interfaces for the audio protocol schema in `src/types/protocol.ts` and wizard-specific types in `src/types/wizard.ts`.
   - Captured enums such as `StepType`, term unions, and instrumentation descriptor types to align code with the protocol vocabulary.

3. **Externalise constants and initial state**
   - Moved the vocabulary map and helper constants into `src/constants/vocabulary.ts` for reuse and easier maintenance.
   - Encapsulated the wizards default data shape inside `src/constants/initialState.ts` so both context and tests can import a single source of truth.

4. **Centralise state management with context + store**
   - Replaced component-level `useState` with a dedicated Zustand store exposed via `WizardContext.tsx`.
   - Provided setters for step control, instrumentation flow, and opt-in flags (`addSecondaryGenre`, `addTheory`).

5. **Modularise wizard flow logic**
   - Crafted reusable hooks: `useWizardSteps` builds the step configuration array; `useWizardNavigation` handles next/previous step traversal; `useInstrumentationFlow` encapsulates the multi-step instrument sub-wizard state machine.
   - Utility helpers (`utils/dataPaths.ts`, `utils/genreHelpers.ts`, `utils/instrumentation.ts`, `utils/jsonHighlight.ts`) now hold formerly inline logic such as path-based state updates, subgenre filtering, and syntax highlighting.

6. **Decompose UI into focused components**
   - Split the original JSX blocks into composable pieces: `WizardLayout`, `WizardStep`, `TextInputStep`, `AskStep`, `TermSelector`, `InstrumentationWizard`, `JsonPreview`, and `FinalStep`.
   - Ensured styling parity by reusing Tailwind classes from the prototype while cleaning up nested conditional rendering.

7. **Maintain feature parity**
   - Preserved conditional rendering for secondary genres, music theory input, and vocal metadata.
   - Recreated the instrumentation sub-wizard, including skip behaviour, descriptor/role suggestions, and multi-instrument support.
   - Kept the live JSON preview and export actions (copy/download) intact.
   - Implemented the restart guard so the wizard resets only after an export action, matching the prototype UX.

8. **Project hygiene and tooling**
   - Added TypeScript-driven linting via `npm run lint` (tsc `--noEmit`).
   - Locked dependencies with `package-lock.json` and documented compile-time issues surfaced by strict typings (current blockers in `InstrumentationWizard.tsx` related to term unions).

## Verification

- Installed dependencies inside `app/` (`npm install`).
- Executed the type check workflow (`npm run lint`); the run currently fails due to mismatched term types in `InstrumentationWizard.tsx`. These diagnostics are captured for follow-up.

## Outstanding Follow-ups

- Resolve the TypeScript union mismatches surfaced by the lint step so the build passes.
- Normalise vocabulary strings (e.g., ensure slug formats like `progressive_metal` match the prototype) and reconcile extra descriptor values not present in the original document.
- Review npm audit warnings (two moderate severity advisories) and patch if practical.

This conversion lays the groundwork for a maintainable codebase while retaining the wizards original behaviour and visual design. Future work can iterate on the flagged follow-ups to fully close the loop.
