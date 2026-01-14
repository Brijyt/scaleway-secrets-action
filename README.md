# Scaleway Secrets Action

GitHub Action to fetch secrets from Scaleway Secret Manager and substitute them in configuration files.

## Features

- Fetches secrets from Scaleway Secret Manager
- Supports hierarchical paths for application-specific secrets
- Caches API calls for performance
- Clear error messages for missing secrets

## Usage

```yaml
- name: Checkout
  uses: actions/checkout@v4

- name: Fetch and substitute secrets
  uses: brijyt/scaleway-secrets-action@v1
  with:
    config: .github/configs/deploy-config.json
    environment: dev
    project-id: ${{ vars.SCW_PROJECT_ID }}
  env:
    SCW_SECRET_KEY: ${{ secrets.SCW_SECRET_KEY }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `config` | Path to the configuration file | Yes | - |
| `environment` | Environment name (`dev`, `staging`, `prod`) | Yes | - |
| `project-id` | Scaleway project ID | Yes | - |
| `region` | Scaleway region | No | `fr-par` |

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SCW_SECRET_KEY` | Scaleway API secret key | Yes |

## Configuration File Format

The configuration file should use `${...}` syntax for variable substitution:

```json
{
  "environment_variables": {
    "DB_HOST": "${DB_HOST}",
    "API_KEY": "${/my-app/API_KEY}"
  }
}
```

### Variable Path Resolution

| Pattern | Scaleway Path |
|---------|---------------|
| `${VAR_NAME}` | `/{env}/VAR_NAME` |
| `${/app/VAR_NAME}` | `/{env}/app/VAR_NAME` |

### Example

For environment `dev`:
- `${DB_HOST}` → fetches from `/dev/DB_HOST`
- `${/integration-api/CLIENT_ID}` → fetches from `/dev/integration-api/CLIENT_ID`

## Scaleway Secret Manager Structure

Organize your secrets in Scaleway with this structure:

```
/dev/
  ├── DB_HOST              # Shared secrets
  ├── DB_PORT
  └── integration-api/     # App-specific secrets
        ├── CLIENT_ID
        └── CLIENT_SECRET
/staging/
  └── ...
/prod/
  └── ...
```

## License

MIT
