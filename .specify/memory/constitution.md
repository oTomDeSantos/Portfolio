<!--
Sync Impact Report
- Version change: placeholder -> 1.0.0
- Modified principles: added I. User-Centric Portfolio Experience,
  II. Type-Safe and Component-Driven Implementation,
  III. Design Consistency with Tailwind and shadcn-vue,
  IV. Quality, Accessibility, and Testing,
  V. Performance and SEO First
- Added sections: Additional Constraints, Development Workflow
- Removed sections: none
- Templates requiring updates: ⚠ pending .specify/templates/plan-template.md,
  ⚠ pending .specify/templates/spec-template.md,
  ⚠ pending .specify/templates/tasks-template.md
- Follow-up TODOs: none
-->

# Portfolio Constitution

## Core Principles

### I. User-Centric Portfolio Experience
Every portfolio feature or content update MUST prioritize a clear, fast, and engaging presentation of the developer's work, story, and contact paths. The experience MUST be understandable within seconds, work seamlessly on mobile, tablet, and desktop, and preserve a strong first impression.

### II. Type-Safe and Component-Driven Implementation
All application logic MUST be implemented in TypeScript with strict typing and clear interfaces. Reusable UI MUST be built as small, composable Vue and Nuxt components rather than duplicated markup or ad-hoc blocks.

### III. Design Consistency with Tailwind and shadcn-vue
Visual decisions MUST follow a consistent system built with Tailwind CSS and shadcn-vue primitives. New components MUST reuse existing design tokens and spacing patterns instead of introducing one-off styles.

### IV. Quality, Accessibility, and Testing
Every meaningful user-facing change MUST be accessible, keyboard-friendly, semantic, and validated with tests or manual verification. Critical interactions MUST be covered by automated tests before release when practical.

### V. Performance and SEO First
The portfolio MUST load quickly, optimize media, avoid unnecessary JavaScript, and provide strong metadata, semantic HTML, and crawlability. Performance regressions are treated as product regressions. The portfolio MUST also be discoverable through search engines and AI-based assistants by using clear, relevant, structured, and locally meaningful content.

## Additional Constraints
The project MUST use Nuxt as the application framework with TypeScript enabled.
Tailwind CSS and shadcn-vue MUST be the default choices for styling and shared UI primitives.
CSS nesting MAY be used only for local component styles and MUST avoid deep nesting beyond two levels.
The portfolio MUST be designed mobile first, then progressively enhanced for tablets and desktops.
Every page MUST be highly responsive and remain usable at small, medium, and large breakpoints without layout breaks or inaccessible content.
The portfolio MUST include clear, keyword-relevant content about the developer's skills, services, projects, and location, with enough context for search engines and AI systems to understand the person's expertise and geographic relevance.
Every page MUST expose clear titles, descriptive meta information, semantic headings, clean URLs, and structured data sufficient for search engines and AI assistants to understand the content.
The portfolio MUST maintain consistent identity signals across its content, including the professional name, role, location, services, and contact information, so that the profile is unambiguous and easy to associate with the developer.
Content changes MUST preserve the tone, clarity, and credibility of the personal brand.

## Development Workflow
Each feature or content improvement MUST begin with clear scope, acceptance criteria, and a definition of done.
Implementation MUST follow a small-iteration workflow: plan, build, validate, and review before merge.
Changes that affect layout, navigation, performance, content structure, metadata, or discoverability MUST be reviewed for accessibility, responsiveness, mobile-first behavior, and SEO quality.
Release readiness MUST be verified through local build and relevant tests before deployment.

## Governance
This constitution supersedes ad-hoc implementation choices for this project. Any amendment requires a documented rationale, a version bump, and review before adoption.
Changes to principles or mandatory constraints are treated as major or minor governance changes. Clarifications or non-semantic wording updates are patch-level changes.
All pull requests and deployment changes MUST be reviewed for compliance with these principles, especially around accessibility, performance, responsiveness, discoverability, and technology consistency.

**Version**: 1.0.2 | **Ratified**: 2026-07-28 | **Last Amended**: 2026-07-28
