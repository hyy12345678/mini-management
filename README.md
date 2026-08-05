# mini-management

`mini-management` is the coordination repository for the Mini workspace. It contains the single editable cross-project roadmap, architectural decisions that span repositories, and manual validation records.

## Repositories

- `../mini-compiler/`: WXML/WXSS compiler, bundler, and application asset pipeline.
- `../MiniFramework/`: Android host, V8 runtime, bridge, renderer, and platform APIs.
- `./`: cross-project planning and verification records.

## Documents

- [ROADMAP.md](ROADMAP.md): authoritative cross-project progress, priorities, dependencies, and automated validation baseline.
- [DECISIONS.md](DECISIONS.md): durable architectural decisions that affect more than one repository.
- [VALIDATION.md](VALIDATION.md): deferred manual device, WebView DevTools, and end-to-end validation checklist.

## Working Agreement

1. Keep implementation and repository-local design details in the owning code repository.
2. Update `ROADMAP.md` only for cross-project milestones, dependencies, or shared validation status.
3. Add a decision to `DECISIONS.md` when a choice changes contracts between compiler, runtime, Android host, or renderer.
4. Record manual validation results in `VALIDATION.md`; do not mark a manual item complete from build output alone.
5. Commit code changes in `mini-compiler` and `MiniFramework` independently. Commit their shared status update here separately.

## Typical Flow

1. Implement and test the owning change in one or both code repositories.
2. Run the applicable compiler and Android validation.
3. Commit the code repositories independently.
4. Update this repository with the resulting roadmap, decision, or validation state.
5. Commit `mini-management` with a documentation-focused message.
