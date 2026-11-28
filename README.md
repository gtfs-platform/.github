# gtfs-platform

Public transit timetables built on GTFS (static schedules) and GTFS-RT (realtime updates).
The platform is city-agnostic: switching cities takes configuration, not code changes.
It starts with Łódź.

Status: early development. The backend is in progress; the other repositories are placeholders.

## Repositories

- [docs](https://gitlab.com/m4teusz-korzeniowski/gtfs-platform/docs) — the domain and the product: what is built and why.
- [backend](https://gitlab.com/m4teusz-korzeniowski/gtfs-platform/backend) — the backend: the `gtfs-api` application, a Java and Spring Boot API serving stops, routes and departures from GTFS and GTFS-RT.
- [mobile](https://gitlab.com/m4teusz-korzeniowski/gtfs-platform/mobile) — the Android app in Kotlin, consuming the backend API.
- [infra](https://gitlab.com/m4teusz-korzeniowski/gtfs-platform/infra) — VPS setup and deployment.
- [ai-workspace](https://gitlab.com/m4teusz-korzeniowski/gtfs-platform/ai-workspace) — the rules and tools AI agents share across all repositories.
