# onça

Real virtual machines, from the ioctl up :)

## What?

`onça` is a dependency-free virtual machine monitor in Rust that talks to
`/dev/kvm` through ioctls it defines itself, with no QEMU, no rust-vmm crates
and no Docker. It boots unmodified Linux kernels in microVMs with a serial
console, virtio block and network devices, and snapshot/restore of the whole
machine. CLI-first: `onca run bzImage`, `onca snapshot`, `onca resume`.

## Why?

`weebsd` emulates a CPU in the browser, and `ramal` simulates a cluster on one
machine. `onça` is the real thing underneath both: hardware virtualization,
where every exit, every device register and every snapshot byte is code you
wrote. It's also what `ramal` could deploy into, for real isolation measured in
milliseconds.

## Hardcore feature

The full VM lifecycle on raw KVM:

- The vCPU run loop, handling MMIO and port I/O exits by hand, with multiple
  vCPUs
- Guest memory setup, PVH/Linux boot protocol, and dirty-page tracking
- virtio-blk and virtio-net (split virtqueues, MMIO transport) written from the
  virtio 1.2 spec, with a TAP backend on the host
- Snapshot and restore of vCPU registers, memory and device state, including
  incremental snapshots that write only dirty pages

## Verifiable

- An unmodified distribution Linux 6.x kernel boots to `/bin/sh` on the serial
  console, and CI checks the boot log for the expected milestones (CPUs up,
  virtio devices probed, root mounted).
- Inside the guest, `fio` with `verify=crc32c` runs for an hour on virtio-blk
  with zero verification errors, and the data survives a guest reboot.
- `iperf3` between guest and host over virtio-net sustains at least 5 Gbit/s for
  10 minutes with no errors.
- Restore is exact: the vCPU registers, memory hash and device state read back
  after a restore match the snapshot byte for byte, and a deterministic workload
  (compressing a fixed file) gives the same checksum whether it starts before
  the snapshot or after the resume.
- A minimal guest kernel goes from VM creation to `/bin/sh` in under 150 ms,
  measured in CI.
- A hostile guest suite (malformed virtio descriptors, descriptor loops,
  out-of-range addresses, MMIO to unmapped regions) runs in CI. Each attack is a
  test that passes only if the host process stays alive and the guest either
  gets an error or is stopped.
- 24 hours of fuzzing the virtqueue parsers turns up no panics or out-of-bounds
  accesses.

## Scope

About 6 weeks: KVM plumbing and serial; memory, boot protocol and multiple
vCPUs; virtio-blk and a real kernel boot; virtio-net and TAP; snapshot and
restore; hostile guest suite, fuzzing and CI gates.
