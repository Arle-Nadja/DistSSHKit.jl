category: breaking

- Use the shared `cancel!` API for queue jobs, detached processes and run directories. Drop imports of retired Run internals. Drivers can call `DistSSHKit.resolve_output_dir!`.
