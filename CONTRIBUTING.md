# Contributing

Contributions are welcome. By participating, you agree to maintain a respectful and constructive environment.

For coding standards, testing patterns, architecture guidelines, commit conventions, and all
development practices, refer to the **[Development Guide](https://github.com/rios0rios0/guide/wiki)**.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) v2+

## Development Workflow

1. Fork and clone the repository
2. Create a branch: `git checkout -b feat/my-change`
3. Make your changes
4. Build the affected service and run it against a lab host you are authorised to scan (every
   service reads its target from `TARGET_HOST`):
   ```bash
   docker compose build <service>
   TARGET_HOST=<lab-host> docker compose up <service>
   ```
5. Commit following the [commit conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow)
6. Open a pull request against `main`
