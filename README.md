# monorepo-multi-modules

Example OrchStep **monorepo** hosting several modules under one registry scope.

Modules live at `modules/@mycompany/<name>/` and are versioned independently
with `<name>/vX.Y.Z` git tags.

## Use it

```yaml
registries:
  mycompany:
    url: github.com/orchstep/monorepo-multi-modules

modules:
  - name: greet
    source: "@mycompany/module1"
    version: "^1.0.0"
```

Or install directly:

```bash
orchstep module install @mycompany/module1@v1.0.0    # needs the registries: config, or:
orchstep module install github.com/orchstep/monorepo-multi-modules   # whole-repo (single module) — N/A here
```

| Module | Task | Description |
|--------|------|-------------|
| `@mycompany/module1` | `greet` | Greet someone |
| `@mycompany/module2` | `add`   | Add two numbers |
| `@mycompany/module3` | `upper` | Uppercase a string |
