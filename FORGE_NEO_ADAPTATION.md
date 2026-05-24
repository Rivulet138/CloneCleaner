# Forge Neo Adaptation

This fork adapts CloneCleaner for sd-webui-forge-neo.

## Scope

- Uses Forge Neo's `modules.infotext_utils` where available instead of the legacy A1111 `generation_parameters_copypaste` module.
- Keeps the import fallback for older A1111-compatible runtimes.

## Validation

- Modified Python files compile under the Forge Neo Python environment.

