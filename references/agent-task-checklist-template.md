# Agent Task Checklist

## Before Editing

- [ ] Read `knowledge-base/entry/index.md`.
- [ ] Read `knowledge-base/entry/task-routing.md`.
- [ ] Read `knowledge-base/operations/health-report.md`.
- [ ] Resolve blocking `PARTIAL` or `FAIL` gaps relevant to the task.
- [ ] Locate code through `knowledge-base/knowledge/code-entry-map.md`.
- [ ] Read relevant module `main-code`, `flow-map`, and diagrams.

## Risk Checks

- [ ] API/DTO compatibility checked.
- [ ] Business rule evidence checked.
- [ ] DB/table/SQL impact checked.
- [ ] State transition impact checked.
- [ ] MQ/async/job impact checked.
- [ ] External dependency impact checked.
- [ ] Rollback or compensation path understood.

## After Editing

- [ ] Run the smallest relevant verification command.
- [ ] Update affected knowledge-base files when facts changed.
- [ ] Update `operations/changelog.md` for major knowledge-base updates.
