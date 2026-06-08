# Devcontainer With Git Worktrees

The default `.devcontainer/devcontainer.json` is optimized for Codespaces prebuilds and the usual one-repository-per-container workflow. For local development with several sibling Git worktrees, use the optional `pg_durable Shared Worktrees` configuration in `.devcontainer/shared-worktrees/devcontainer.json`.

## Layout

Place worktrees under the same parent directory:

```text
repos/
  pg_durable/
  pg_durable-feature-a/
  pg_durable-feature-b/
```

For example:

```bash
git clone https://github.com/microsoft/pg_durable.git pg_durable
cd pg_durable
git worktree add ../pg_durable-feature-a -b feature-a
git worktree add ../pg_durable-feature-b -b feature-b
```

## Starting The Shared Container

1. Open one worktree in VS Code.
2. Run `Dev Containers: Reopen in Container`.
3. Choose `pg_durable Shared Worktrees` if VS Code asks which configuration to use.

The config bind-mounts the parent directory at `/worktrees`, sets the current worktree as the initial workspace, and keeps the container running after a VS Code window closes. On Linux, it also mounts the parent directory at the same absolute path inside the container so Git can resolve linked worktree `.git` files that point back to the main checkout.

## Opening More Worktrees In The Same Container

After the shared container is running, open another VS Code window and use `Dev Containers: Attach to Running Container`. Then open the desired folder inside the container, such as:

```text
/worktrees/pg_durable-feature-a
/worktrees/pg_durable-feature-b
```

This is the important distinction: `workspaceMount` makes all sibling worktrees visible inside one container, but opening each local worktree with `Dev Containers: Reopen in Container` can still create separate containers. To reuse the existing container, attach to the running container and open the sibling folder from `/worktrees`.

## pg_durable Notes

- The `onCreateCommand` runs once when the shared container is created. It installs Rust, cargo-pgrx, PostgreSQL 17, and builds the worktree that created the container.
- The pgrx and PostgreSQL toolchain lives in the container user home, so it is shared by all attached worktrees.
- Build outputs remain per worktree because each worktree has its own `target/` directory.
- If two worktrees run local PostgreSQL at the same time, they can conflict on the same pgrx-managed port and data directory. Stop one test server before starting another, or use separate ports/data directories for concurrent runs.
- This configuration is intended for Linux/WSL local development. macOS and Windows hosts may need a different same-path mount strategy because Git worktree metadata can contain host-specific absolute paths.
