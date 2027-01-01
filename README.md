# blood-ui

Dropfish's fork of the Blood package closure it consumes (`pkg/ui` and its
workspace-sibling dependencies). The `pkg/` tree matches the tagged upstream Blood
release except for Dropfish's changes to `pkg/ui` (quick-terminal host hooks,
menu actions, glass controls, notifications, launch-at-login, updates,
links/search, and perf/reliability hooks). See `NOTICE.md` for attribution and
`git log` for the Dropfish commits.

Tags:

- `v0.0.25-dropfish.1` — Blood v0.0.25 packages + Dropfish `pkg/ui` changes through patch 0016.
- `v0.0.25-dropfish.2` — adds the patch 0017 `pkg/ui/mac/shell_mac.m` changes (config watch, occlusion, log level, crash handler) and fixes the crash-handler warning so the fork's tests compile with `-Werror`.
- `v0.0.27-dropfish.1` — rebased onto Blood v0.0.27 (`635fdfc3b31d20361847ba01d5da6d3fd8193937`), keeping both upstream `blood_ui_show_alert` and Dropfish's `pkg/ui` host hooks and find-bar flags.
- `v0.0.28-dropfish.1` — rebased onto Blood v0.0.28 (`c3b7430d145ebedb7248e0b92a86780d14c8c211`).
- `v0.0.29-dropfish.1` — rebased onto Blood v0.0.29 (`e81cbcb1b714fe58b5f7105029795fb684385674`).
- `v0.0.30-dropfish.1` — Blood v0.0.30 (`c28f09053cb2fdabfd3bd6ee6aa8222ad3614309`); the package closure is unchanged from v0.0.29, so this tag carries the same Dropfish UI implementation with current release documentation.

## Updating from a new Blood release

1. Check out the new Blood tag in a separate clone.
2. Save Dropfish's `pkg/ui` diff: `git diff <import-commit>..<dropfish-commit> -- pkg/ui > /tmp/dropfish-ui.patch`.
3. Copy the closure listed in `workspace.blood` from the new Blood checkout's `pkg/` over this repo's `pkg/` (replacing the old files).
4. Reapply the diff with `git apply --3way /tmp/dropfish-ui.patch` and resolve conflicts.
5. Run `blood test pkg/ui/window_host_tests.blood`, `blood test pkg/ui/terminal/session_tests.blood`, and `blood test pkg/ui/desktop/desktop_tests.blood`.
6. Commit, tag `vX.Y.Z-dropfish.1`, push the tag, then update Dropfish's `package.blood` tag and run `blood pkg lock`.
