# Bivvy Shared Configs

Example shared base configs for testing Bivvy's `extends:` and `template_sources:` features.

## Usage

### As an extends source

```yaml
extends:
  - https://raw.githubusercontent.com/bivvy-dev/shared-configs/main/base.yml
```

### As a template source

```yaml
template_sources:
  - name: shared
    type: git
    url: https://github.com/bivvy-dev/shared-configs.git
    path: templates
```
