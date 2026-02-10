# compose-flatten

See your effective Docker Compose configuration after all merges.

---

## The problem

- `docker-compose.yml` + `docker-compose.override.yml` + profile files = confusion
- `extends` chains make it hard to see the final configuration
- "What does this service actually look like after all overrides?"
- Debugging requires mentally merging multiple files

---

## What it does

- Merges base + override + profile compose files
- Resolves `extends` chains completely
- Outputs a **single effective configuration**
- Shows exactly what Docker Compose will see
- Clean, formatted YAML output

---

## New in v2.0

- **Origin tracking** — shows which file each value came from
- **Profile support** — filter by active compose profiles
- **Merge reports** — detailed log of all merge actions
- **Stable ordering** — deterministic output for reliable diffs

---

## Example

Given these files:

**docker-compose.yml:**
```yaml
services:
  api:
    image: node:18
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
```

**docker-compose.override.yml:**
```yaml
services:
  api:
    volumes:
      - ./src:/app/src
    environment:
      NODE_ENV: development
      DEBUG: "true"
```

**Result:**
```
$ compose-flatten merge

services:
  api:
    image: node:18
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src
    environment:
      NODE_ENV: development
      DEBUG: "true"
```

---

## Commands

```bash
# Merge files in current directory
compose-flatten merge

# Merge specific files in order
compose-flatten merge -f docker-compose.yml -f docker-compose.prod.yml

# Output to file
compose-flatten merge -o effective-compose.yml

# JSON output
compose-flatten merge --format json

# Show merge trace (what came from where)
compose-flatten merge --trace
```

---

## Merge rules

Following Docker Compose specification:

| Field Type | Behavior |
|------------|----------|
| **Scalars** | Override (image, command) |
| **Arrays** | Append unique or replace |
| **Maps** | Deep merge |
| **Volumes** | Append by target path |
| **Ports** | Append by container port |
| **Environment** | Merge by key |

---

## Use cases

- **Debugging**: "What's the actual ports list after all merges?"
- **Documentation**: Generate effective config for team review
- **CI validation**: Ensure merged config is valid
- **Migration**: Flatten extends chains into single files

---

## Scope

- Local development and testing only
- Read-only analysis of compose files
- No Docker daemon interaction
- No container management
- No telemetry, no network calls

---

## Common problems this solves

- "docker compose config output"
- "merge docker compose override files"
- "see effective docker compose configuration"
- "docker compose extends resolution"
- "flatten docker compose files into one"
- "debug docker compose override"
- "docker compose profile merge"

---

## Get it

👉 [Download on Gumroad](https://ecent.gumroad.com/l/dkwwhf)

---

## Related tools

| Tool | Purpose |
|------|---------|
| **[stackgen](https://github.com/ecent119/stackgen)** | Generate Docker Compose stacks |
| **[compose-diff](https://github.com/ecent119/compose-diff)** | Compare compose files |
| **[compose-prune](https://github.com/ecent119/compose-prune)** | Remove unused resources |
| **[envmerge](https://github.com/ecent119/envmerge)** | Resolve environment variables |

---

If this tool saved you time, consider starring the repo.

---

## License

MIT — this repository contains documentation and examples only.
