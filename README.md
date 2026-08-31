# FE-AA1: Motion & State Micro-interactions

A system of interactive buttons designed with intentional motion choreography to communicate component state shifts without abrupt layout snaps.

## Deliverables & Features

- **5 Distinct States:** Idle, Hover/Focus, Loading, Success, Error.
- **Testing Triggers:** Dedicated evaluator buttons to force `Success` and `Error` states on demand.
- **System Design (Optional Flex):** Features a secondary button ("Delete Item") sharing identical motion timing tokens and feedback behaviors.
- **Interruptible & Accessible:** Prevents spam-clicks, supports keyboard focus indicators, and honors `prefers-reduced-motion`.

## Motion Rationale & Easing Choices

- **Duration (200ms):** Selected to match human reaction visual speed. Fast enough to prevent UI delay, yet long enough to clarify state shifts.
- **Easing (`cubic-bezier(0.16, 1, 0.3, 1)`):** Creates an expressive entrance curve that mimics physical spring tension upon tap.
- **Compositor Optimizations:** Animates exclusively via `transform` and `opacity` to avoid triggering browser layout recalculations (eliminating layout thrash).