# Forge Core Engine

Forge Core Engine is the reusable Flutter foundation I built while developing [Commander’s Forge](https://github.com/Konzhen/commanders-forge-showcase), a tabletop army-building app. It brings together a composable data model, reusable interface blocks, and theming so an app can share common behavior and still have its own identity.

## The problem

Different tabletop systems use different fields, rules, and ways to group units. Hard-coding those assumptions into every screen makes new variants harder to support. I wanted to reuse things like editing a list or displaying statistics while keeping each app in charge of its workflows and visual identity.

## Architecture at a glance

~~~mermaid
flowchart TD
  App["Host application · workflows and visual identity"] --> API["Forge Core Engine · Flutter package interface"]
  API --> Data["Data model · entities, components and recipes"]
  API --> UI["UI · reusable blocks and layouts"]
  API --> Theme["Presentation · themes and renderers"]
  API --> Storage["Storage service"]
~~~

## Decisions and trade-offs

### Compose the data model

An entity gains capabilities through components for things like statistics, tags, custom fields, or lists of other entities. Recipes describe which components belong together. This gives related concepts a common vocabulary while letting a unit and a squad carry different data. It also means the model needs explicit rules for which components can be combined.

### Give interface blocks a narrow API

Blocks expose a small set of options and use named layout areas and shared theme values. I chose this to make composition more predictable, including when using AI-assisted development. There is less freedom to customize each instance, so common visual choices live in the theme, and the host app can handle exceptions where it needs to.

### Keep the frame and the artwork independent

I chose a layered approach for decorative frames. A parameterized drawing provides the base shape, and optional artwork can be added at specific corners or edges. A frame can then resize consistently across screens while preserving illustrated details. The trade-off is that each decorative element needs deliberate placement and sizing.

## A concrete example

Commander’s Forge shows how these decisions come together in a product. A unit blueprint can carry statistics, tags, and custom fields, while a squad can group units. The app supplies the army-building workflow and the visual identity. The engine package has its own tests covering the data model, storage, and reusable UI.

[See Commander’s Forge in action](https://github.com/Konzhen/commanders-forge-showcase)

## Work with me

I’m open to Flutter development roles and custom application projects. If you’re building an app with several workflows, configurable data, or a distinct visual identity, I’d be happy to discuss which parts can be reused and which should be built for your product. [Find me on GitHub](https://github.com/Konzhen).

This repository contains the public architecture case study. The engine source is private.
