# AeroLoop

**Specification and prototype archive for an autonomous CFD wing shape optimizer.**

> **Status: specification only. No runnable application is committed.**
> The two ZIP files are archived Vite/React dashboard prototypes that use
> mock data. They are not extracted, built, or wired to a CFD pipeline.

## Repository contents

| File | Contents |
|---|---|
| [`Aeroloopspec.md`](Aeroloopspec.md) | Original AeroLoop specification bundle: constitutional rules, agent registry, data model, geometry parameters, API/message contracts, metrics, and stages 0–9. |
| [`Aeroloopspecnew.md`](Aeroloopspecnew.md) | Expanded architecture/specification suite with stage requirements, plans, tasks, and implementation guidance. |
| `complete-aeroloop-functional-build.zip` | Archived React/Vite dashboard prototype with mock experiment data, pages for Dashboard, Experiments, Geometry, Pipeline, Swarm, GEP, Knowledge Graph, Wiki, and Settings. |
| `complete-aeroloop-build-and-dashboardGLM.zip` | Earlier archived dashboard variant with mock data and alternate component layout. |

## Intended system

AeroLoop is a spec-driven, always-on optimization loop for aircraft wing aerodynamics:

1. Mutate wing geometry parameters within bounds.
2. Generate and validate a mesh.
3. Run a CFD solve under strict resource limits.
4. Extract results and compute the composite objective metric.
5. Keep or revert the experiment using deterministic rules.
6. Compile findings into a wiki and knowledge graph.
7. Periodically evolve the genome (GEP) and coordinate swarm agents.

The specification defines stages 0–9, Turbo-based monorepo boundaries, agent
personas, message protocols, database schema, and API contracts. Treat the
specs as the source of truth when implementing the backend, worker pipeline,
and UI.

## Security and safety notes

- Keep `.env` files, CFD solver credentials, API tokens, and SSH keys out of
  version control. Commit only example values in `.env.example`.
- Run CFD solvers and untrusted geometry inputs in isolated workers with CPU,
  memory, disk, and timeout limits. Mesh/solver failures must halt or revert.
- Never let an LLM agent bypass deterministic metric thresholds, parameter
  bounds, keep/revert rules, or the git safety rules in `CLAUDE.md`.
- The zip prototypes are front-end mockups only. Do not expose them as a real
  control panel without authentication and server-side validation.
- No live secrets were found in the committed documents during this review.

## Next steps

Extract one dashboard prototype into a workspace only when you are ready to
build it, add the missing backend/CFD worker packages described by the specs,
add tests for stage contracts and keep/revert decisions, and add CI.
