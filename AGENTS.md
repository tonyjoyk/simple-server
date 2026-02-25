# Simple Server - Agent Instructions

## Cursor Cloud specific instructions

### Overview

Simple Server is a Ruby on Rails 6.1 backend for tracking hypertensive patients. It includes an API for the Simple Android app and a web-based admin dashboard.

### System Dependencies

- **Ruby 2.7.8** (via rbenv at `~/.rbenv`; requires OpenSSL 1.1.1 at `/opt/openssl-1.1.1`)
- **Node.js 18.11.0** (via nvm)
- **PostgreSQL 14** (apt repo: `apt.postgresql.org`)
- **Redis** (for Sidekiq, caching, and call sessions)
- **Bundler 2.4.22** / **Yarn** for package management

### Shell Environment

Every shell session must source rbenv and nvm before running Ruby/Rails commands:

```bash
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm use 18.11.0
```

### Starting Services

Before running the app or tests, start PostgreSQL and Redis:

```bash
sudo pg_ctlcluster 14 main start
sudo redis-server --daemonize yes
```

### Key Gotchas

- **pg_query gem**: Requires `bundle config build.pg_query "--with-cppflags=-DHAVE_STRCHRNUL"` due to glibc 2.39 incompatibility on Ubuntu 24.04. The update script handles this automatically.
- **PostgreSQL auth**: `/etc/postgresql/14/main/pg_hba.conf` is configured for trust auth (no password) for local connections.
- **Prometheus Exporter errors** in logs are harmless — no exporter runs locally.
- **db:seed** is run automatically by `db:setup`. Running `db:seed` separately after `db:setup` will fail with duplicate record errors.
- **Test DB**: Use `RAILS_ENV=test rails db:drop db:create` then `psql -U ubuntu -d simple-server_test -f db/structure.sql` to reset the test database. The `db:structure:load` task may throw a deprecation error.

### Common Commands (see README for details)

| Task | Command |
|---|---|
| **Run server** | `bundle exec rails server -p 3000` |
| **Run all services** | `foreman start -f Procfile.dev` |
| **Lint** | `bundle exec standardrb` |
| **Tests** | `bundle exec rspec` (or `bin/rspec`) |
| **Specific test** | `bundle exec rspec spec/models/user_spec.rb` |
| **Seed data** | `bundle exec rails db:reset` |

### Admin Dashboard Credentials (seeded)

- Email: `admin@simple.org`
- Password: `Resolve2SaveLives`
- URL: `http://localhost:3000`
