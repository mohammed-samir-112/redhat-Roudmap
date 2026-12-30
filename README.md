# RHCSA (EX200) Official Study Roadmap

This roadmap is structured directly around the official **Red Hat Certified System Administrator (EX200)** exam objectives. Use the checkboxes (`- [ ]`) to track your progress, and pay close attention to the exam notes under each item.

---

## 1. Understand and Use Essential Tools

- [ ] **Access a shell prompt and issue commands with correct syntax**
  > *Note:* Master Bash shortcuts like `Ctrl+R` (reverse search) and `Tab` completion to save valuable time during the exam.
- [ ] **Use input-output redirection (`>`, `>>`, `|`, `2>`, etc.)**
  > *Note:* Understand the difference between overwriting and appending, redirecting `stderr` (`2>`), combining streams (`&>`), and using `tee`.
- [ ] **Use `grep` and regular expressions to analyze text**
  > *Note:* Focus on `grep -E`, `-i`, and `-v` along with core regex anchors (`^`, `$`, `.*`). Practice extracting specific lines from files in `/etc`.
- [ ] **Access remote systems using SSH and switch users in multiuser targets**
  > *Note:* Know the practical difference between `su user` and `su - user` regarding loading environment variables.
- [ ] **Archive, compress, unpack, and uncompress files using `tar`, `gzip`, `bzip2`, and `xz`**
  > *Note:* For `tar`, remember `-c` (create), `-x` (extract), and `-t` (list). Modern `tar` auto-detects compression formats when extracting.
- [ ] **Create and edit text files using terminal editors (`vim` / `nano`)**
  > *Note:* Mastering basic `vim` commands (search `/`, search-and-replace, copy/paste, jump to lines) will dramatically speed up config editing.
- [ ] **Create, delete, copy, and move files/directories, and locate files with `find`**
  > *Note:* Using `find` with `-exec` (e.g., searching by owner, permissions, or size and copying results to a target directory) is a classic exam task.
- [ ] **Create hard and soft (symbolic) links**
  > *Note:* Always verify with `ls -li` to observe identical inode numbers for hard links versus different inodes for symlinks.
- [ ] **List, set, and change standard `ugo/rwx` permissions and ownership (`chmod`, `chown`)**
  > *Note:* Be comfortable with both symbolic and octal modes, and understand how execute (`x`) permission behaves on directories vs. files.
- [ ] **Locate, read, and use system documentation (`man`, `info`, `/usr/share/doc`)**
  > *Note:* This is your most important skill. Practice using `apropos`, `man -k`, and searching for `/EXAMPLE` inside `man` pages instead of blind memorization.

---

## 2. Create Simple Shell Scripts

- [ ] **Conditionally execute code using `if`, `test`, and `[ ]`**
  > *Note:* Check `man test` to quickly recall file test operators (`-f`, `-d`, `-e`) and numeric (`-eq`, `-gt`) vs. string comparisons.
- [ ] **Use looping constructs (`for`, `while`) to process files and command-line input**
  > *Note:* Practice writing scripts that iterate over a list of users or files and apply a conditional check to each item.
- [ ] **Process script inputs (`$1`, `$2`, `$@`, `$#`) and exit codes (`$?`)**
  > *Note:* Never forget the shebang (`#!/bin/bash`), making the script executable (`chmod +x`), and testing it with invalid arguments.
- [ ] **Process output of shell commands within a script (Command Substitution)**
  > *Note:* Use the modern `$(command)` syntax and practice combining it with variables and I/O redirection.

---

## 3. Operate Running Systems

- [ ] **Boot, reboot, and shut down a system normally and switch between `systemd` targets**
  > *Note:* Distinguish between `systemctl isolate` (immediate switch) and `systemctl set-default` (persistent default boot target).
- [ ] **Interrupt the boot process to gain access and reset the `root` password**
  > *Note:* Practice booting with `rd.break`, remounting `/sysroot` as read-write, `chroot /sysroot`, changing the password, and running `touch /.autorelabel` so SELinux doesn't block login.
- [ ] **Identify CPU/memory-intensive processes, kill processes, and adjust scheduling priority**
  > *Note:* Practice `ps aux`, `top`, `kill`, `pkill`, `nice`, and `renice` (remember: lower nice value = higher priority).
- [ ] **Manage tuning profiles using `tuned-adm`**
  > *Note:* Check the recommended profile with `tuned-adm recommend`, apply it with `tuned-adm profile`, and ensure the `tuned` service is enabled.
- [ ] **Locate and interpret system logs and configure persistent journals (`journalctl` & `/var/log`)**
  > *Note:* To make `journald` persistent across reboots, set `Storage=persistent` in `/etc/systemd/journald.conf` or create `/var/log/journal`.
- [ ] **Start, stop, and check network services (`systemctl`) and securely transfer files (`scp`, `sftp`, `rsync`)**
  > *Note:* Know the difference between `enable`, `start`, and `mask`. Use `rsync -av` to transfer files while preserving permissions.

---

## 4. Configure Local Storage

- [ ] **List, create, and delete partitions on MBR and GPT disks (`fdisk`, `parted`)**
  > *Note:* Run `udevadm settle` or `partprobe` after modifying partition tables, and always set the proper partition type (LVM or Swap).
- [ ] **Create and manage Physical Volumes (PV), Volume Groups (VG), and Logical Volumes (LV)**
  > *Note:* Practice creating a VG with a specific Physical Extent (PE) size (`-s`) and creating an LV by extent count (`-l`) or exact size (`-L`).
- [ ] **Configure systems to mount file systems at boot by UUID or label via `/etc/fstab`**
  > *Note:* Golden rule: after any edit to `/etc/fstab`, run `systemctl daemon-reload` and `mount -a` to catch syntax errors before rebooting.
- [ ] **Add new swap partitions/volumes persistently without damaging existing data**
  > *Note:* Workflow: `mkswap` -> add entry to `/etc/fstab` -> activate with `swapon -a` -> verify with `swapon --show`.

---

## 5. Create and Configure File Systems

- [ ] **Create, mount, unmount, and use `vfat`, `ext4`, and `xfs` file systems**
  > *Note:* Use `lsblk -f` and `blkid` to inspect filesystem types and UUIDs before editing `/etc/fstab`.
- [ ] **Extend existing Logical Volumes and their underlying file systems**
  > *Note:* Use `lvextend -r` to resize the filesystem automatically (supports both `xfs` and `ext4`). Remember that `xfs` cannot be shrunk.
- [ ] **Mount and unmount network file systems using NFS and configure `autofs`**
  > *Note:* Master direct maps, indirect maps, and wildcard (`*`) maps in `autofs` (commonly tested for mounting remote `/home` directories).
- [ ] **Create and configure set-GID directories for collaboration and diagnose permission problems**
  > *Note:* Set-GID (`2xxx`) makes new files inherit the directory's group; Sticky Bit (`1xxx`) prevents users from deleting others' files. Also practice ACLs (`setfacl`/`getfacl`).

---

## 6. Deploy, Configure, and Maintain Systems

- [ ] **Schedule tasks using `at`, `cron`, and `systemd` timers**
  > *Note:* Reference `/etc/crontab` or `man 5 crontab` during the exam to verify field order, and ensure `crond` / `atd` services are running.
- [ ] **Configure time service clients using `chrony`**
  > *Note:* Edit `/etc/chrony.conf`, restart `chronyd`, and verify synchronization with `chronyc sources -v`.
- [ ] **Install and update software packages from Red Hat Network, remote repositories, or local files (`dnf`, `rpm`)**
  > *Note:* Creating a `.repo` file in `/etc/yum.repos.d/` for `BaseOS` and `AppStream` is usually the very first task on the exam. Practice `dnf config-manager`.
- [ ] **Modify the system bootloader (`GRUB2`)**
  > *Note:* After editing `/etc/default/grub`, apply changes with `grub2-mkconfig -o /boot/grub2/grub.cfg` (and familiarize yourself with `grubby`).

---

## 7. Manage Basic Networking

- [ ] **Configure IPv4 and IPv6 addresses and network settings using `nmcli`**
  > *Note:* Avoid manually editing network files when possible; `nmcli` is faster and less error-prone. Always activate changes with `nmcli con up` and verify with `ip a` and `ip r`.
- [ ] **Configure hostname and hostname resolution (`/etc/hosts` & DNS)**
  > *Note:* Use `hostnamectl set-hostname` and verify name resolution with `getent hosts` or `dig`.
- [ ] **Restrict network access using `firewalld` (`firewall-cmd`)**
  > *Note:* Always include `--permanent`, run `firewall-cmd --reload`, and verify with `firewall-cmd --list-all`.

---

## 8. Manage Users and Groups

- [ ] **Create, delete, and modify local user accounts (`useradd`, `usermod`, `userdel`)**
  > *Note:* Pay attention to common requirements: setting a specific UID (`-u`), a non-interactive shell (`/sbin/nologin`), or supplementary groups (`-aG`).
- [ ] **Change passwords and adjust password aging for local user accounts (`passwd`, `chage`, `/etc/login.defs`)**
  > *Note:* Know the difference between setting defaults for *new* users (`/etc/login.defs`) vs. modifying *existing* users (`chage`).
- [ ] **Create, delete, and modify local groups and group memberships (`groupadd`, `groupmod`)**
  > *Note:* Always verify user and group configurations with `id <username>`.
- [ ] **Configure superuser access (`sudo`) via `/etc/sudoers.d` and `visudo`**
  > *Note:* Create a drop-in file inside `/etc/sudoers.d/` using `visudo -f` to validate syntax and avoid breaking the main `/etc/sudoers` file.

---

## 9. Manage Security

- [ ] **Configure default file permissions (`umask`)**
  > *Note:* Know how to make `umask` persistent for a specific user (`~/.bashrc`) or system-wide (`/etc/profile`).
- [ ] **Configure key-based authentication for SSH and adjust `sshd` settings**
  > *Note:* Use `ssh-keygen` and `ssh-copy-id`, and double-check permissions on `~/.ssh` (`700`) and `authorized_keys` (`600`).
- [ ] **Set enforcing and permissive modes for SELinux (temporary and persistent)**
  > *Note:* Check with `getenforce` and set persistently in `/etc/selinux/config`. Never disable SELinux on the exam!
- [ ] **List, identify, and restore SELinux file, process, and port contexts**
  > *Note:* Use `semanage fcontext -a` followed by `restorecon -Rv` for files, and `semanage port -a` for non-standard ports (e.g., running `httpd` on port 82).
- [ ] **Use boolean settings to modify system SELinux settings and diagnose policy violations**
  > *Note:* Use `setsebool -P` to make changes persistent. Practice reading `/var/log/audit/audit.log` and using `sealert` to troubleshoot denials.

---

## 10. Manage Containers

- [ ] **Find, retrieve, and inspect container images (`podman search/pull/inspect`, `skopeo`)**
  > *Note:* Practice logging into private registries with `podman login` and inspecting remote images without pulling them via `skopeo inspect`.
- [ ] **Build a container image from a `Containerfile` and run/manage rootless containers**
  > *Note:* Focus on rootless containers; always log in directly via `ssh user@localhost` instead of `su` to avoid `systemd` user session environment issues.
- [ ] **Attach persistent storage to a container with SELinux context and port mapping**
  > *Note:* When bind-mounting volumes (`-v /host:/container:Z`), the `:Z` flag is essential to relabel the SELinux context so the container can access the files.
- [ ] **Configure a rootless container to start automatically as a `systemd` service**
  > *Note:* Master both **Podman Quadlets** (`~/.config/containers/systemd/`) and traditional unit generation, and never forget `loginctl enable-linger <user>` so the service starts at boot without login.

---

## Strategic Exam Notes

1. **Build a Practical Lab Environment:** The exam is 100% hands-on with zero multiple-choice questions. Set up two VMs using **KVM/QEMU (`virt-manager`)** running **RHEL** (free via Red Hat Developer Subscription) or **Rocky/AlmaLinux**. Add two extra virtual disks to practice partitioning and LVM, and use **Snapshots** to break and reset your lab quickly.
2. **Master Offline Documentation:** You will have no internet access during the exam. Train yourself to rely on `man -k`, `apropos`, `/EXAMPLE` searches inside `man` pages, and the `selinux-policy-doc` package (e.g., `man httpd_selinux`).
3. **The Reboot Rule:** Red Hat's grading script reboots your machines before evaluating them. Any configuration that does not survive a `reboot` (missing `--permanent`, broken `/etc/fstab`, container without `enable-linger`) scores zero. Make `reboot` your final verification step after every practice lab.
4. **Verify Your RHEL Version Before Booking:** Core objectives remain largely identical between RHEL 9 and RHEL 10, but minor shifts exist (such as **Podman Quadlets** replacing `podman generate systemd`, or `flatpak` management). Always review the official Red Hat EX200 objectives page two weeks before your exam date.
5. **Practice Troubleshooting, Not Just Happy Paths:** After finishing each domain, intentionally break something (corrupt `fstab`, change a service port, serve web content from a custom directory with SELinux enforcing) and practice diagnosing it from `journalctl` logs alone.