# Agentic AI for Zotero

A research automation package for scientific evidence extraction, source provenance, annotation classification, validated update planning and verification of saved Zotero changes. The package incorporates safeguards developed during the Frozen-37 review.

## Usage

Start with [SKILL.md](SKILL.md) and the [quick reference](QUICK_REFERENCE.md). The [correction contract](ZOTERO_AGENTIC_WEAKNESS_CORRECTIVE_ACTION_CONTRACT.md) and [weakness register](WEAKNESS_REGISTER.json) are mandatory before any live annotation update.

## Validation and safety

Production annotation updates remain disabled until all seven outstanding papers satisfy the required evidence, geometry and quality checks. The register records paper-specific requirements; do not substitute a preliminary inventory for a verified annotation target.

Validate source provenance, scientific role, units, duplicate handling, PDF identity and native annotation geometry. Back up the target, verify saved changes, and check second-run idempotency. Unresolved conflicts or source inconsistencies block updates.

## Documentation

- [Test gates](TEST_GATES.md) and [state transitions](STATE_MACHINE.json).
- [Frozen-37 casebook](NUS_FROZEN37_CASEBOOK.md) and [error taxonomy](ERROR_FAIL_WIN_TAXONOMY.json).
- [Teaching playbook](TEACHING_PLAYBOOK.md) and [prompt library](PROMPT_LIBRARY.md).
- [Package manifest](MANIFEST.json).

The package describes and controls a research workflow; it does not establish production readiness or independent scientific validation.
