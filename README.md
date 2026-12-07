# Rails 7 + Ruby 3 + Postgres devcontainer template

A GitHub template repository containing a [dev container](https://containers.dev/) for Ruby on Rails development: Ruby 3.2, Rails 7.1 and a PostgreSQL database, wired together with Docker Compose. Use it as the starting point for a new Rails app so you do not have to install Ruby, Rails or Postgres on your own machine.

The setup is based on the [`ruby-rails-postgres` template](https://github.com/devcontainers/templates/tree/main/src/ruby-rails-postgres) from the Dev Containers project.

> **Heads up:** as of this writing the container does not build and the database container's first start fails. See [Known issues](#known-issues) before relying on it.

## Requirements

- [Docker](https://www.docker.com/) (Docker Desktop or any engine that supports Docker Compose)
- [Visual Studio Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), or another editor or tool that supports the dev container spec (for example the [Dev Containers CLI](https://github.com/devcontainers/cli) or GitHub Codespaces)

## Using this template

1. On GitHub, click **Use this template** at the top of this repository, then **Create a new repository**.
2. Clone your new repository.
3. Open the folder in VS Code and run **Dev Containers: Reopen in Container** from the command palette (VS Code also offers this in a prompt when it detects `.devcontainer/`). The first start builds the image and can take a few minutes.
4. Update the hardcoded names for your repository (see [Customizing](#customizing)).

## What the devcontainer provides

Everything below comes from the files in `.devcontainer/`.

| Item | Details | Where |
| --- | --- | --- |
| Base image | `mcr.microsoft.com/devcontainers/ruby:1-3.2-bullseye` (Ruby 3.2 on Debian 11 "bullseye"; the exact Ruby patch version is whatever that image tag currently points to) | `Dockerfile` |
| Rails | `gem install rails -v "~> 7.1.0"`, so the latest 7.1.x at build time | `Dockerfile` |
| Other gems | `webdrivers` | `Dockerfile` |
| OS packages | `npm`, `yarn`, `postgresql-client` (the `psql` client) | `Dockerfile` |
| PostgreSQL | The `postgres:latest` image, **not pinned to a version**, in its own `db` container with a persistent `postgres-data` volume | `docker-compose.yml` |
| Database credentials | User `postgres`, password `postgres`, database `postgres` | `docker-compose.yml` |
| Forwarded ports | `3000` (Rails) and `5432` (Postgres) | `devcontainer.json` |
| Workspace | Your repository is mounted under `/workspaces` and opened at `/workspaces/<repository folder name>` | `docker-compose.yml`, `devcontainer.json` |
| Codespaces | `RAILS_DEVELOPMENT_HOSTS` is set so the Rails server accepts GitHub Codespaces port-forwarding domains | `Dockerfile` |

The `app` container runs `sleep infinity` so it stays up, and shares the `db` container's network (`network_mode: service:db`).

## Starting a new Rails app

These steps follow the comments in `docker-compose.yml`. I could not run them end to end because of the [known issues](#known-issues) below, so treat them as the intended flow.

1. In a terminal inside the container, generate the app with Postgres as the database:

   ```sh
   rails new . --database=postgresql
   ```

   (Or generate it into a subfolder, for example `rails new myapp --database=postgresql`.)

2. In `config/database.yml`, set the Postgres credentials from `docker-compose.yml`. Per the comment in that file, the host is `db` (the compose service name):

   ```yaml
   development:
     <<: *default
     host: db
     username: postgres
     password: postgres
     database: myapp_development
   ```

3. Create the databases and start the server:

   ```sh
   bin/rails db:prepare
   bin/rails server
   ```

4. Open http://localhost:3000. Port 3000 is forwarded by `devcontainer.json`.

## Customizing

- **Folder name.** The last line of the `Dockerfile` is `WORKDIR /workspaces/rails-7-ruby-3-postgres-template`, which is the template's own name. `devcontainer.json` picks up the folder name automatically (`${localWorkspaceFolderBasename}`), but the `WORKDIR` does not, so change it to match your repository's name.
- **Display name.** The `name` in `devcontainer.json` ("Ruby on Rails & Postgres") is shown in VS Code.
- **Versions.** Change the base image tag (`1-3.2-bullseye`) for a different Ruby or Debian version, and the `~> 7.1.0` requirement for a different Rails version. Pin the Postgres image in `docker-compose.yml` (for example `postgres:16`) instead of `latest` so a rebuild does not change the major version under an existing data volume.
- **Extra packages.** The `Dockerfile` has commented-out spots for additional OS packages, gems and global Node packages.
- **After create.** `devcontainer.json` has a commented-out `postCreateCommand` (for example `bundle install && rake db:setup`) that you can enable once your app exists.
- **Ports.** Edit `forwardPorts` in `devcontainer.json`.
- **Database credentials.** They live in the `db` service's `environment` in `docker-compose.yml`. They are for local development only.

## Known issues

These are what I saw when building the files in this repository as they are committed.

- **The image does not build.** `docker compose build` fails at the `apt-get` step. The first error is that the Yarn apt repository's signing key cannot be verified (`NO_PUBKEY 62D54FD4003F6525`) because the base image ships a Yarn apt source. With that source removed, the build then failed with 404s from the Debian 11 security mirror for `nodejs` packages. Debian 11 is a very old base, so moving to a newer base image tag is probably needed.
- **The database container's first start fails.** `docker-compose.yml` mounts `./create-db-user.sql` into `/docker-entrypoint-initdb.d/`, but that file is not in this repository. Docker creates a directory in its place, and the Postgres init step fails with `could not read from input file: Is a directory`.
