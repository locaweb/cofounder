# Kamal secrets examples

The deploy needs three dotenv files under `.kamal/` at the repo root. Each section below names the exact destination file and shows its example content. Write **only the contents of the code block** to that file (no Markdown, no fences), then adapt it as described in the deploy skill.

## `.kamal/secrets-common`

Shared by every environment.

```sh
# KAMAL_REGISTRY_PASSWORD comes from secrets.GITHUB_TOKEN in the workflow step -- NOT a user-created secret or PAT
KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD
MY_SECRET=$MY_SECRET
```

## `.kamal/secrets.preview`

The default preview environment uses unsuffixed names.

```sh
POSTGRES_PASSWORD=$POSTGRES_PASSWORD
DATABASE_URL=postgres://postgres:${POSTGRES_PASSWORD}@db:5432/postgres
```

## `.kamal/secrets.production`

Any other environment maps to names suffixed with the environment name (here `_PRODUCTION`).

```sh
POSTGRES_PASSWORD=$POSTGRES_PASSWORD_PRODUCTION
DATABASE_URL=postgres://postgres:${POSTGRES_PASSWORD_PRODUCTION}@db:5432/postgres
```
