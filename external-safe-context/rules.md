# External SAFe context — personal rules

## 1. Generic, reusable framework only
The purpose of the `ai-save-multiagent` project is to keep only general rules that are valid
for different organizations/companies. As part of an outsourcing company, I want to work on
different projects while reusing the same structure and rules described here.
The project must not contain anything domain-specific (finance or any other domain).

## 2. Single target folder for all generated output
All communication between agents/subagents must be located in the folder pointed to by
`env-configuration.yaml`. All context and all files must be generated there — use it as the
target folder. However, all project-management rules and communication must be clearly
separated from the code.

## 3. Specification-driven development (SDD)
For all generated code, the requirements must be generated as well (specification-driven
development), so that if the business requirements change, the code can easily be regenerated.

## 4. All markdown documents live under docs/
Every markdown file that an agent generates or creates must be stored under the `docs` folder
of `${TARGET_WORKSPACE_DIR}`, using the pattern:
`${TARGET_WORKSPACE_DIR}/docs/{role-that-produces-the-document}/{document-name}.{document-extension}`

## 5. Document structure per role
Each role produces the documents, and uses the sections, defined for it in
`external-safe-context/document-structure.md`. Roles must follow that structure.
