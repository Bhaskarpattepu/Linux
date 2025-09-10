# Linux
📂 1. /bin -> usr/bin
The /bin directory traditionally stored essential user binaries required for basic system operation, such as ls, cp, and bash. In modern Linux systems, /bin is a symbolic link to /usr/bin, following the usr-merge movement. These binaries are needed even in single-user or emergency mode. This separation ensured the system could boot with minimal tools before /usr was mounted. Today, since most systems mount /usr early, /bin exists mainly for backward compatibility.
These commands are universally available across user types.Contains binary executables.
Purpose: Essential user commands like ls, cp, echo, grep, bash.
DevOps: Core shell utilities used in Dockerfiles, shell scripts, and CI/CD jobs. Without this, most pipelines break.
Testing: Automation scripts (bash + Python) rely on /bin/sh or /bin/bash as their shell. Selenium/Grid setups, API tests often run through shell commands.

📂 2. /boot
Purpose: Holds kernel, initrd (initial RAM disk), GRUB loader files.
The /boot directory contains the kernel (vmlinuz-*), the initial RAM disk (initrd or initramfs), and the bootloader configuration (GRUB). During system startup, the BIOS/UEFI firmware loads the bootloader from /boot, which in turn loads the kernel and initrd into memory. Initrd provides essential drivers and modules needed before the root filesystem is mounted. In modern systems, especially with UEFI, /boot/efi is often mounted separately. That’s why /boot is sometimes kept on its own partition, to ensure the system can boot even if / is encrypted or on LVM.

DevOps: Rarely touched directly, but relevant when managing kernel updates for Kubernetes worker nodes, or troubleshooting boot failures in cloud VMs.
Testing: You usually won’t interact much here unless doing system-level testing (e.g., testing upgrades, kernel-level debugging).

📂 3. /dev
Purpose: Device files (block/character devices like disks, USBs, /dev/null, /dev/random).
The /dev directory holds device files that represent hardware and pseudo-devices. Instead of interacting with hardware directly, Linux uses the device-as-a-file model. Examples include /dev/sda for disks, /dev/null for discarding output, and /dev/random for entropy. Modern systems use udev to dynamically manage /dev entries as devices are attached or removed. This allows the kernel to expose devices consistently to applications.
DevOps: In containers, /dev may be limited. Kubernetes uses /dev for mounting volumes and networking. Debugging disks (/dev/sda) or performance monitoring often needs this.
Testing: Test environments that simulate I/O heavy workloads or need mock devices (like fake serial ports for IoT testing).

📂 4. /etc
Purpose: System-wide configuration files (/etc/passwd, /etc/ssh/, /etc/nginx/).
The /etc directory contains system-wide configuration files. It includes essential files like /etc/passwd and /etc/shadow for user management, /etc/ssh/ for SSH configs, and /etc/systemd/ for service definitions. According to the FHS, /etc should only contain static configuration and not binaries or runtime files. This makes /etc the primary target for configuration management tools (Ansible, Puppet, etc.), because it centralizes system settings in one place.

DevOps: 🔥 The heart of configuration management. Ansible, Chef, Puppet, Helm charts → all eventually manage /etc/ configs.
Testing: API/middleware tests often require configs (DB connection strings, mock endpoints). Config files in /etc help replicate real prod-like test environments.

📂 5. /home
Purpose: User home directories. Each developer/tester gets one.
The /home directory holds personal directories for users, such as /home/alice. Each user stores documents, dotfiles (e.g., .bashrc, .ssh/), and personal application settings here. In enterprise environments, /home is often mounted on NFS or other network storage, allowing users to retain their environment across multiple servers. Having /home on a separate partition also protects user data during OS reinstalls.

DevOps: Often used in bastion hosts for SSH keys, .ssh/config, kubeconfig files. DevOps tools (Terraform, kubectl) store creds here.
Testing: QA automation engineers may keep test scripts, logs, Python virtualenvs here. CI agents (Jenkins slaves, GitLab runners) often run under a /home/jenkins user.

📂 6. /init
Purpose: Your output shows a custom init binary (bootstraps the system).
DevOps: Docker containers often override init with lightweight managers (tini, dumb-init) to handle zombie processes.
Testing: Rarely touched directly, but in containerized test environments, using a good init avoids test failures due to stuck processes.

📂 7. /lib, /lib32, /lib64, /libx32
Purpose: Shared libraries (.so files) for system programs.
These directories contain shared libraries (.so files) and kernel modules required by binaries in /bin and /sbin. On 64-bit systems, /lib64 contains 64-bit libraries, while /lib32 supports 32-bit compatibility. The dynamic linker (ld-linux.so) uses these directories when loading executables. Missing libraries here cause errors like “error while loading shared libraries”. Multi-architecture support ensures binaries compiled for different ABIs run correctly.

DevOps: When building minimal Docker images, missing /lib dependencies cause “cannot open shared object file” errors. Understanding library paths is key.
Testing: If tests rely on native libraries (e.g., Selenium + ChromeDriver), you may need correct .so files inside containers.

📂 8. /lost+found
Purpose: Recovered files after a crash (ext filesystems).
The /lost+found directory is created automatically on ext filesystems. It is used by the filesystem check utility (fsck) to recover orphaned files after crashes or corruption. Each recovered file is assigned an inode number and placed here. Normally it remains empty, but its existence ensures filesystem recovery can restore files without losing them entirely.

DevOps: Helps in disk recovery after server crashes. Rarely used in cloud-native workflows.
Testing: Practically irrelevant for automation testing.

📂 9. /media
Purpose: Auto-mounted removable media (USB, CD).
The /media directory is the standard location where removable media (USB drives, CDs, DVDs) are automatically mounted. Tools like udisks and desktop environments use /media/<username>/<device> to provide access. This separation avoids cluttering /mnt, which is reserved for manual mounts by administrators.

DevOps: Barely used in cloud/containers, but in on-prem setups, might store external data backups.
Testing: Could be used for performance/load testing with large external datasets.

📂 10. /mnt
Purpose: Temporary mount point for filesystems.

The /mnt directory is a conventional mount point for administrators. Unlike /media, it is not used automatically but serves as a temporary location for mounting filesystems manually (e.g., mount /dev/sdb1 /mnt). In enterprise and recovery scenarios, /mnt is frequently used to access filesystems of other installations.

DevOps: Cloud volumes (EBS, Azure disks, NFS, Ceph) are mounted here. In Kubernetes, Persistent Volumes often map here.
Testing: Useful for integration tests where data persistence/storage is needed. Example: QA tests DB mounted at /mnt/db.

📂 11. /opt
Purpose: Optional software, third-party apps.
The /opt directory is reserved for third-party and vendor software that does not conform to the standard Linux hierarchy. Applications like Google Chrome or Oracle Java often install under /opt/vendor/app. This keeps /usr reserved for distribution-managed packages while isolating vendor software. By convention, locally installed software that is not part of the system package manager should reside here.

DevOps: Many enterprise tools (Splunk, Grafana, Jenkins, Postman agent) get installed under /opt.
Testing: Test tools (SoapUI, JMeter) are often put here. QA can configure automation agents installed in /opt.

📂 12. /proc
Purpose: Virtual filesystem with kernel & process info (/proc/cpuinfo, /proc/meminfo, /proc/[pid]).
The /proc directory is a pseudo-filesystem that provides a real-time view of kernel and process information. Files like /proc/cpuinfo, /proc/meminfo, and /proc/[pid]/status are generated dynamically by the kernel. Tools like ps and top rely on /proc to display process information. Since it’s not stored on disk, /proc reflects the current state of the kernel and processes at the moment of access.

DevOps: Monitoring tools (Prometheus node exporter, top, ps) read from /proc. Debugging container limits (cgroups) → also via /proc.
Testing: Performance testing, load tests → QA checks /proc/stat, /proc/meminfo to validate resource usage.

📂 13. /root
Purpose: Home directory for root user.
The /root directory is the home directory of the root user. Unlike normal users who reside under /home, the root account has a dedicated home under / to ensure accessibility even if /home is not mounted. This is critical during single-user mode or system recovery.
DevOps: Where root-only configs live. Ansible or CI/CD pipelines sometimes need root access → they drop SSH keys here.
Testing: Rarely needed unless your test environment requires root-based automation (dangerous, but sometimes necessary for infra tests).

📂 14. /run
Purpose: Stores runtime info (PIDs, sockets, lock files).
The /run directory is a temporary filesystem (tmpfs) created at boot and holds runtime data like process IDs (/run/*.pid), sockets (/run/docker.sock), and lock files. It replaced the older /var/run to guarantee availability early in the boot process, since /var may not yet be mounted. Its contents are cleared on reboot.
DevOps: Systemd service management, container runtime sockets (/run/containerd/, /run/docker.sock). Core to Kubernetes.
Testing: When automation tests connect to Docker/Kubernetes locally, they indirectly talk via /run/docker.sock.

📂 15. /sbin -> usr/sbin
Purpose: System binaries (ifconfig, iptables, shutdown).
The /sbin directory contains system binaries traditionally reserved for superusers, such as networking tools (ifconfig, iptables) and system management commands. Like /bin, modern Linux merges /sbin into /usr/sbin. While normal users may not typically run these tools, they remain critical for system administration.

DevOps: Networking tools live here. Debugging Kubernetes/VM networking often requires /sbin/ip, /sbin/route.
Testing: Network-heavy tests (microservices, API test harnesses) sometimes rely on simulating network conditions via /sbin/tc.

📂 16. /snap
Purpose: Snap package system (Canonical/Ubuntu).
On Ubuntu-based systems, /snap contains snap packages. Each snap is mounted as a read-only squashfs filesystem under /snap/<package>/<version>. Applications installed via snap run in isolated environments with their dependencies bundled. The /snap/bin directory is added to PATH, making installed applications globally accessible.

DevOps: Used to install modern software quickly (e.g., snap install kubectl).
Testing: Not much unless your QA environment installs test tools via snap.

📂 17. /srv
Purpose: Service data (web server data, FTP, etc.).
The /srv directory is intended to hold service data for system daemons such as HTTP (/srv/www), FTP, or rsync. The FHS defines it as the location where data “served” by the system should reside. While many distributions instead use /var/www, /srv remains a standard-compliant location.

DevOps: Rarely used today, but can hold web assets in on-prem setups.
Testing: Could store test service mocks (e.g., a fake REST service running out of /srv/test-api).

📂 18. /sys
Purpose: Kernel-level info about devices (sysfs).
The /sys directory is a sysfs virtual filesystem that exposes kernel objects, devices, and drivers. For example, /sys/class/net/ shows network interfaces, while /sys/block/ shows block devices. Unlike /proc, which focuses on processes and general kernel state, /sys provides a structured representation of device hierarchy. User-space tools like udevadm depend on /sys to react to hardware events.
DevOps: Debugging hardware inside VMs/containers. Used by Kubernetes to manage devices (GPU, volumes).
Testing: Mostly relevant for performance benchmarking or hardware testing.

📂 19. /tmp
Purpose: Temporary files, auto-deleted.
The /tmp directory is used for temporary files created by programs. It is world-writable but protected with the sticky bit, meaning users can only delete their own files. In many distributions, /tmp is mounted as tmpfs in memory for speed, but this also means its contents vanish after reboot. Programs must not rely on persistence in /tmp.

DevOps: Used by builds, logs, socket files. Docker builds often rely on /tmp.
Testing: Automation frameworks (JUnit, TestNG, Cypress) write temp logs, reports, and screenshots here. QA tip → Check /tmp if tests fail unexpectedly.

📂 20. /usr
Purpose: Secondary hierarchy → user programs, libraries (/usr/bin, /usr/lib).
The /usr directory contains secondary system binaries, libraries, documentation, and shared resources. Its subdirectories include /usr/bin, /usr/lib, /usr/share, and /usr/local. Historically, /usr was mounted read-only from shared network storage, while /usr/local was left writable for local software. The modern usr-merge movement integrates /bin and /sbin into /usr.

DevOps: Most installed software lives here (e.g., kubectl, terraform). Docker images are slimmed by controlling what goes in /usr.
Testing: Test frameworks (Maven, Gradle, Python, NodeJS) → installed under /usr/local. QA often needs this for build/test agents.

📂 21. /var
Purpose: Variable data: logs, caches, spool, databases.
The /var directory contains variable data that changes frequently during normal operation. This includes logs (/var/log), package caches (/var/cache), mail spools, and databases (/var/lib/mysql). Unlike /tmp, /var is persistent across reboots. Because logs and stateful data accumulate here, /var often requires its own partition in production systems to avoid filling up /.

DevOps: 🔥 Critical: /var/log/ for logs, /var/lib/ for databases, /var/run/ for PIDs. CI/CD pipelines rotate logs here.
Testing: For QA, /var/log/ is gold. Debugging test failures → always check logs (/var/log/nginx/error.log, /var/log/syslog).
