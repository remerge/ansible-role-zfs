# Ansible Role for ZFS

Install and configure ZFS kernel modules and pools with Ansible.

The [Contributing Guide](CONTRIBUTING.md) explains how to work with and
contribute to this repository.

## Installing and Upgrading ZFS

The role installs `zfs` and `zfs-dkms` from the zfs-release repository named in
`zfs_repository` (default `zfs-latest`) on hosts that do not have the `zfs`
package yet.

On hosts that already have ZFS, the role leaves the packages and repositories
alone unless `zfs_upgrade` is true. Upgrading replaces the userspace tools
while the old kernel module stays loaded until the next reboot, so set
`zfs_upgrade` only in the run that also reboots the host, with the checks below
around the reboot:

```yaml
- name: Setup storage
  hosts: all
  roles:
    - role: remerge.zfs
      vars:
        zfs_upgrade: "{{ 'update' in ansible_run_tags }}"
```

With `zfs_upgrade: true` the role switches to `zfs_repository`, upgrades `zfs`
and `zfs-dkms` to the newest version there, and on hosts with `kmod-zfs`
replaces it with `zfs-dkms` in the same transaction.

A run with `zfs_upgrade: true` never builds the module for the running kernel,
also on a host that gets ZFS for the first time: AlmaLinux mirrors keep
`kernel-devel` only for the current minor release, and the reboot that follows
needs the module for the next kernel instead (`pre-reboot` builds it). On such
a fresh install the role loads no module, starts no tuning and creates no pools
until a module exists for the running kernel; the module loads at boot, and
the next run creates the pools.

## Checks Around a Reboot

Two task files guard a reboot. Include them from the playbook that reboots:

```yaml
- name: Verify ZFS before the reboot
  ansible.builtin.include_role:
    name: remerge.zfs
    tasks_from: pre-reboot

- name: Reboot
  ansible.builtin.reboot:

- name: Verify ZFS after the reboot
  ansible.builtin.include_role:
    name: remerge.zfs
    tasks_from: post-reboot
```

- `pre-reboot` finds the kernel the host boots next (`grubby --default-kernel`),
  builds the ZFS module for it with DKMS if it is missing or older than the
  installed `zfs` package, and fails the host if that still leaves no matching
  module. It also fails if a pool is not ONLINE, and records the imported pools.
  Without a loaded module (a fresh install in an upgrade run) there are no
  pools to check, and it skips that part.
- `post-reboot` fails the host if the loaded module does not match the `zfs`
  package, if a pool from before the reboot is not imported, or if a pool is
  not ONLINE.

Both pass on hosts without the `zfs` package.
