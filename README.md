# noghosting-index

Open-source building blocks for job boards that want to measure candidate ghosting:
how often, and at which recruitment stage, candidates are left without an answer.

The job board implements the study on its own infrastructure and remains the data controller.
NoGhosting provides the methodology and code, and receives only an aggregated report with no
personal data.

- **[SPEC.md](SPEC.md)**: technology-agnostic specification (data model, schedule, metrics,
  anonymisation, report format). Start here.
- `@noghosting/ghosting-index` (planned): pure TypeScript core, no I/O. Runs in the browser,
  Node and Deno (Supabase Edge Functions).
- `@noghosting/react` (planned): headless React hooks for the apply prompt, check-ins and tracker.
- `test-vectors/` (planned): JSON fixtures for checking any implementation against the spec.
- `templates/rodo/` (planned): consent and privacy-notice templates (PL/EN).

License: MIT.
