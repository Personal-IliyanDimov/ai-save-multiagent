# External SAFe context — meta rules

## 1. Workspace lives outside this project
All files from `workspace/` must be in a folder that is a sibling of `ai-save-multiagent`,
not inside it. The path to that folder must be specified in a variable in a file called
`env-configuration.yaml`, and all files in the `.claude` folder must use that variable to
point to the location. (Consult with me for the variable name.)

**Decision (2026-12-14):** variable name `TARGET_WORKSPACE_DIR`, default value
`../target-workspace-dir` (relative to the `ai-save-multiagent` root).
