# ADR 001: Preserve editability where the source supports it

**Status:** Retrospective record of the current implementation.

## Context

Browser HTML, PDF and Figma expose different information about a visual document. Browser DOM can expose semantic layout; PDF typically describes drawing operations; Canvas/WebGL may expose pixels without corresponding DOM elements.

## Decision

Use the existing DOM-to-Figma conversion engine for editable browser geometry. Reconstruct PDF primitives before conversion, with raster fallback when reconstruction cannot complete safely. Use native browser capture for animation and Canvas/WebGL fidelity. Keep Figma-to-HTML as a separate local plugin.

## Consequences

Text and vectors can remain editable when supported. Auto Layout inference depends on measured geometry. Raster output preserves appearance but loses native editability; PDF reconstruction does not recover original authoring semantics. Figma prototype behaviour is outside the static HTML export contract.

## Evidence

- [Supported input paths and limits](../../README.md)
- [Build scripts](../../package.json)
- [Browser acceptance workflow](../../.github/workflows/web-export.yml)
