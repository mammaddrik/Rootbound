
<p align="center">
  <img src="../../media/images/Linux/Day-15/image_01.png" alt="RootBound-Day-15">
</p>

# Day 15 — Containerization

## Table of Contents

- [Containerization Fundamentals](#containerization-fundamentals)
- [Introduction to Docker](#introduction-to-docker)
- [Docker Images](#docker-images)
- [Docker Containers](#docker-containers)
- [Docker Storage and Volumes](#docker-storage-and-volumes)
- [Docker Networking](#docker-networking)
- [Container Runtime and Standards](#container-runtime-and-standards)
- [Linux Container Isolation Technologies](#linux-container-isolation-technologies)
- [Resource Limits and Container Management](#resource-limits-and-container-management)
- [Docker Compose](#docker-compose)
- [Container Security and Best Practices](#container-security-and-best-practices)
- [Practical Exercises](#practical-exercises)

---


## Containerization Fundamentals

### Understanding Containerization

**Containerization** is an operating system-level virtualization technology that allows applications and their dependencies to run inside isolated environments called **containers**.

A container packages an application together with the libraries, runtime components, configuration files, and other dependencies required to execute it. This makes applications more portable and consistent across different environments.

Instead of installing every application directly on the host operating system, containerization allows multiple applications to run in separate environments while sharing the host operating system's kernel.

#### Why Containerization Is Important

Traditional application deployment can introduce several problems:

- **Dependency conflicts:** Different applications may require incompatible versions of the same libraries.
- **Environment inconsistencies:** Applications may behave differently across development, testing, and production systems.
- **Deployment complexity:** Installing and configuring applications manually can be time-consuming.
- **Resource overhead:** Running a separate virtual machine for every application can consume significant resources.
- **Application isolation:** Applications running directly on the same operating system may interfere with one another.

Containerization addresses many of these problems by providing lightweight, isolated, and reproducible application environments.

#### How Containerization Works

A container does not normally include a complete operating system kernel. Instead, it shares the host kernel while maintaining an isolated execution environment.

A container typically includes:

- Application binaries and executable files.
- Required shared libraries and dependencies.
- Runtime environments such as Python, Node.js, or Java.
- Configuration files.
- Application-specific files and directories.
- Environment variables and startup instructions.

The host operating system provides the kernel and the underlying resources needed to execute containers.

For example, consider a Linux server running three applications:

- A Python web application.
- A Node.js application.
- A MySQL database.

Each application can run inside its own container with separate dependencies and configuration.

```text
+--------------------------------------------------+
|                 Host Operating System            |
|                                                  |
|  +----------------+  +------------------------+  |
|  | Python         |  | Node.js                 |  |
|  | Application    |  | Application             |  |
|  |                |  |                         |  |
|  | Python Runtime |  | Node.js Runtime         |  |
|  | Dependencies   |  | Dependencies            |  |
|  +----------------+  +------------------------+  |
|                                                  |
|  +--------------------------------------------+  |
|  |              MySQL Container               |  |
|  |                                            |  |
|  |              MySQL Server                  |  |
|  +--------------------------------------------+  |
|                                                  |
|  +--------------------------------------------+  |
|  |              Host Linux Kernel             |  |
|  +--------------------------------------------+  |
|                                                  |
|                  Hardware                        |
+--------------------------------------------------+
```

All three containers share the host kernel but maintain separate application environments.

#### Containerization vs. Traditional Application Deployment

In traditional deployment, applications are installed directly on the operating system.

This means their dependencies, configuration files, services, and runtime environments may coexist and potentially conflict.

With containerization, each application can have its own filesystem environment and dependency versions.

| Feature | Traditional Deployment | Containerized Deployment |
|---|---|---|
| Application environment | Shared host environment | Isolated container environment |
| Dependencies | Installed on the host | Packaged with the application |
| Kernel | Host kernel | Shared host kernel |
| Portability | Often environment-dependent | Generally more portable |
| Resource overhead | Depends on installed services | Usually relatively lightweight |
| Isolation | Primarily OS-level permissions | Additional namespace and resource isolation |
| Deployment | Often manually configured | Can be automated and reproduced |

Containerization does not eliminate every deployment problem. Applications still depend on the host kernel, available hardware, network configuration, storage, and compatible CPU architecture.

#### Container Images and Containers

Two important concepts in containerization are **container images** and **containers**.

**Container Image:**

A container image is a packaged, read-only template used to create containers.

It contains the application files, dependencies, filesystem content, and metadata required to start an application.

**Container:**

A container is a running or stopped instance created from an image.

A single image can be used to create multiple containers.

For example:

```text
                 Docker Image
                 nginx:latest
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Container  Container   Container
         A           B          C
```

Each container has its own writable container layer, while image layers can be shared.

Changes made to one container's writable layer do not automatically modify the original image or other containers.

#### Benefits of Containerization

**1. Portability**

Container images can be transferred between compatible systems and executed without manually recreating the entire application environment.

**2. Consistency**

The same image can be used in development, testing, and production, reducing environment-related differences.

**3. Efficient Resource Usage**

Containers generally require fewer resources than full virtual machines because they share the host kernel.

**4. Fast Deployment**

Containers can often be created, started, stopped, and replaced quickly.

**5. Application Isolation**

Namespaces and other Linux security mechanisms help separate processes, networking, filesystems, and resource visibility.

**6. Scalability**

Multiple instances of an application can run simultaneously, allowing workloads to scale according to demand.

**7. Reproducibility**

Images provide a consistent way to package application environments and reproduce deployments.

#### Limitations of Containerization

Although containerization provides many advantages, it also introduces challenges:

- **Shared Kernel:** Containers share the host kernel, so a kernel vulnerability can potentially affect multiple containers.
- **Security Configuration:** Incorrect privileges, mounted host directories, or exposed sockets can weaken isolation.
- **Persistent Storage:** Container writable layers are not designed to replace properly managed persistent storage.
- **Networking Complexity:** Container networks, port mappings, DNS, and firewall rules require proper configuration.
- **Resource Contention:** Containers can compete for CPU, memory, disk I/O, and network bandwidth.
- **Compatibility:** A container generally requires a host kernel compatible with its system calls and architecture.
- **Operational Complexity:** Managing many containers requires monitoring, logging, orchestration, and security practices.

#### Common Containerization Technologies

Several technologies provide container creation, execution, and management capabilities.

| Technology | Description |
|---|---|
| Docker | A platform for building, distributing, and running containers |
| containerd | A container runtime responsible for managing container lifecycle operations |
| runc | A low-level runtime that creates and runs containers according to OCI specifications |
| Podman | A daemonless container management tool |
| LXC | A Linux container technology providing system-level containers |
| Kubernetes | A container orchestration platform for managing containerized workloads |

These technologies do not all serve the same purpose. Some build and manage containers, others execute them, and orchestration platforms manage workloads across multiple machines.

#### Common Containerization Use Cases

Containerization is widely used in different areas of software development and infrastructure management.

**Application Development**

Developers can run applications with consistent dependencies without installing every required component directly on their workstations.

**Microservices Architecture**

Individual services can run in separate containers and communicate through defined network interfaces.

**Continuous Integration and Continuous Deployment (CI/CD)**

Build systems can use containers to create reproducible testing and deployment environments.

**Database Deployment**

Databases can run inside containers when storage persistence, backups, networking, and security are configured correctly.

**Testing and Development Environments**

Temporary containers can provide isolated environments for testing applications, services, and configurations.

**Cloud Infrastructure**

Cloud platforms commonly use containers to package and deploy applications across distributed infrastructure.

---

### Understanding Containers and Virtual Machines

Containers and virtual machines are two different approaches to virtualization.

Both technologies allow multiple workloads to run on the same physical machine, but they achieve isolation differently.

The main difference is that containers share the host operating system kernel, while traditional virtual machines run their own guest operating system kernels.

#### Understanding Virtual Machines

A **Virtual Machine (VM)** is a software-based computer that emulates hardware resources such as CPUs, memory, storage devices, and network interfaces.

Virtual machines are generally managed by a software layer called a **hypervisor**.

Each virtual machine runs its own operating system, including its own kernel.

A typical virtual machine architecture looks like this:

```text
+--------------------------------------------------+
|                  Physical Hardware               |
+--------------------------------------------------+
|                    Hypervisor                    |
+--------------------------------------------------+
|                                                  |
|  +----------------------+  +------------------+  |
|  | Virtual Machine 1    |  | Virtual Machine 2|  |
|  |                      |  |                  |  |
|  | Guest OS             |  | Guest OS         |  |
|  |                      |  |                  |  |
|  | Application A        |  | Application B    |  |
|  | Libraries            |  | Libraries        |  |
|  +----------------------+  +------------------+  |
|                                                  |
+--------------------------------------------------+
```

Each virtual machine has its own guest operating system and kernel.

This provides strong separation between virtual machines, although the actual security boundary also depends on the hypervisor and its configuration.

#### Understanding Hypervisors

A **hypervisor** is responsible for creating, running, and managing virtual machines.

There are two common hypervisor categories.

**Type 1: Bare-Metal Hypervisor**

A Type 1 hypervisor runs directly on the physical hardware.

It manages hardware resources and provides virtual hardware to guest operating systems.

Examples include:

- VMware ESXi
- Microsoft Hyper-V
- Xen
- KVM-based virtualization environments

KVM is implemented as part of the Linux kernel and is commonly used with QEMU to provide complete virtual machines.

**Type 2: Hosted Hypervisor**

A Type 2 hypervisor runs as an application on top of an existing host operating system.

Examples include:

- Oracle VirtualBox
- VMware Workstation
- VMware Fusion

The host operating system manages the physical hardware, while the hypervisor manages virtual machines.

#### Understanding Containers

A container is an isolated process or group of processes running on a host operating system.

Unlike a traditional virtual machine, a container does not require its own guest kernel.

Linux provides isolation through kernel features such as:

- Namespaces
- Control groups (cgroups)
- Capabilities
- Seccomp
- Linux Security Modules (LSM)

A typical container architecture looks like this:

```text
+--------------------------------------------------+
|                  Physical Hardware               |
+--------------------------------------------------+
|              Host Operating System               |
+--------------------------------------------------+
|                Shared Linux Kernel               |
+--------------------------------------------------+
|                                                  |
|  +----------------------+  +------------------+  |
|  | Container 1          |  | Container 2      |  |
|  |                      |  |                  |  |
|  | Application A        |  | Application B    |  |
|  | Libraries            |  | Libraries        |  |
|  | Dependencies         |  | Dependencies     |  |
|  +----------------------+  +------------------+  |
|                                                  |
+--------------------------------------------------+
```

Each container receives an isolated environment, but its processes ultimately execute through the same host kernel.

#### Containers vs. Virtual Machines

| Feature | Containers | Virtual Machines |
|---|---|---|
| Virtualization level | Operating system level | Hardware level |
| Kernel | Shared host kernel | Separate guest kernel |
| Operating system | Application environment and user space | Complete guest OS |
| Startup time | Usually seconds or less | Usually longer |
| Resource usage | Generally lower | Generally higher |
| Isolation | Process and resource isolation | Virtual hardware and guest OS isolation |
| Portability | Portable across compatible container hosts | Portable across compatible hypervisors |
| Operating system compatibility | Requires compatible host kernel | Can run different guest operating systems |
| Density | Usually higher | Usually lower |
| Typical use | Application deployment | Full OS environments |

These are general characteristics rather than absolute rules. Startup time, resource usage, and isolation depend on the implementation and configuration.

#### When to Use Containers

Containers are suitable when:

- Applications need consistent deployment environments.
- Multiple services require different dependency versions.
- Fast application startup is important.
- Workloads need to scale dynamically.
- Development and production environments should remain consistent.
- Applications are designed to run as isolated services.

For example, a development team may run a web server, API, cache, and database in separate containers.

#### When to Use Virtual Machines

Virtual machines are suitable when:

- A workload requires a different operating system kernel.
- Full operating system isolation is required.
- Kernel-level customization is necessary.
- Legacy applications require a complete operating system environment.
- Strong separation between different operating system instances is important.

For example, a Linux host can run a Windows virtual machine for software that requires Windows.

#### Can Containers and Virtual Machines Work Together?

Yes. Containers and virtual machines are frequently used together.

A common architecture runs containers inside a Linux virtual machine.

```text
+--------------------------------------------+
|              Physical Hardware             |
+--------------------------------------------+
|                 Hypervisor                 |
+--------------------------------------------+
|                                            |
|             Linux Virtual Machine          |
|                                            |
|  +--------------------------------------+  |
|  |             Linux Kernel             |  |
|  +--------------------------------------+  |
|  |             Container Runtime        |  |
|  +--------------------------------------+  |
|  |                                      |  |
|  |  +-------------+  +-------------+    |  |
|  |  | Container A |  | Container B |    |  |
|  |  +-------------+  +-------------+    |  |
|  |                                      |  |
|  +--------------------------------------+  |
|                                            |
+--------------------------------------------+
```

This architecture combines hardware-level virtualization with operating system-level containerization.

It is widely used in cloud infrastructure and container orchestration platforms.

---

### Understanding Container Architecture

Container architecture describes the components and technologies responsible for creating, distributing, running, and managing containers.

Understanding this architecture helps explain what happens when a command such as `docker run` is executed.

#### Main Components of Container Architecture

A container environment typically consists of the following components:

1. Container Images
2. Container Runtime
3. Container Engine
4. Container Registry
5. Host Operating System
6. Linux Kernel

Each component has a specific responsibility.

#### 1. Container Images

A container image is an immutable template used to create containers.

It contains the filesystem content and metadata needed to run an application.

Images are commonly built from multiple layers.

For example, an image might contain:

```text
+--------------------------------+
| Application Files              |
+--------------------------------+
| Application Dependencies       |
+--------------------------------+
| Runtime Environment            |
+--------------------------------+
| Base Image                     |
+--------------------------------+
```

Each layer represents a set of filesystem changes.

Image layers can be reused across multiple images, reducing storage requirements and download times.

Most Docker images use a layered filesystem and a content-addressable storage model.

#### 2. Container Runtime

A container runtime is responsible for executing and managing containers.

There are different runtime layers.

**High-Level Runtime**

A high-level runtime manages operations such as:

- Image management.
- Container lifecycle management.
- Snapshot and filesystem management.
- Runtime configuration.
- Communication with lower-level runtimes.

Examples include:

- containerd
- CRI-O

**Low-Level Runtime**

A low-level runtime is responsible for creating the actual container execution environment.

It configures namespaces, cgroups, filesystem mounts, process settings, and other runtime properties.

A common example is `runc`.

The Open Container Initiative (OCI) defines standards that help different container tools and runtimes work together.

#### 3. Container Engine

A container engine provides the interface and functionality used to build, manage, and run containers.

Docker is a common example.

Docker provides tools for:

- Building images.
- Downloading images.
- Creating containers.
- Starting and stopping containers.
- Managing networks.
- Managing volumes.
- Inspecting containers.
- Viewing application logs.

Users generally interact with Docker through its command-line interface.

For example:

```bash
docker run -d --name web-server nginx
```

This command asks Docker to create and start a container from the `nginx` image.

#### 4. Container Registry

A container registry is a service used to store and distribute container images.

Registries allow users and organizations to upload, download, version, and share images.

Common registries include:

- Docker Hub
- GitHub Container Registry
- Amazon Elastic Container Registry
- Google Artifact Registry
- Azure Container Registry

The general workflow is:

```text
Developer
    |
    v
Build Container Image
    |
    v
Push Image to Registry
    |
    v
Pull Image from Registry
    |
    v
Run Container
```

For example:

```bash
docker pull nginx
docker run -d --name web nginx
```

The first command downloads the image if it is not already available locally. The second creates and starts a container.

#### 5. Host Operating System

The host operating system provides the environment in which containers execute.

It is responsible for:

- Managing physical hardware.
- Providing the Linux kernel.
- Managing processes and threads.
- Managing memory.
- Managing storage devices.
- Providing network interfaces.
- Enforcing system-level security policies.

Containers depend on the host operating system for kernel services.

#### 6. Linux Kernel

The Linux kernel provides the fundamental mechanisms that make container isolation possible.

Important kernel features include:

| Kernel Feature | Purpose |
|---|---|
| Namespaces | Isolate system resources and process visibility |
| cgroups | Control and account for resource usage |
| Capabilities | Divide root privileges into smaller permissions |
| Seccomp | Restrict available system calls |
| LSM | Apply mandatory access control policies |
| OverlayFS | Provide layered filesystem functionality |

These features work together to create isolated and controlled execution environments.

#### How Docker Architecture Works

Docker uses a client-server architecture.

Its main components include:

- Docker CLI
- Docker daemon
- Docker API
- containerd
- runc
- Linux kernel

The Docker CLI sends requests to the Docker daemon through the Docker API.

The daemon manages Docker resources and coordinates container lifecycle operations.

A simplified architecture looks like this:

```text
+-----------------------------+
|          Docker CLI         |
+-----------------------------+
              |
              | Docker API
              v
+-----------------------------+
|       Docker Daemon         |
|           dockerd           |
+-----------------------------+
              |
              v
+-----------------------------+
|          containerd         |
+-----------------------------+
              |
              v
+-----------------------------+
|            runc             |
+-----------------------------+
              |
              v
+-----------------------------+
|         Linux Kernel        |
|                             |
|  Namespaces | cgroups       |
|  Capabilities | Seccomp     |
+-----------------------------+
              |
              v
+-----------------------------+
|       Running Container     |
+-----------------------------+
```

This is a simplified representation. Actual implementations may include additional components such as image services, snapshotters, networking plugins, and runtime shims.

#### What Happens When a Container Starts?

Consider the following command:

```bash
docker run -d --name web-server -p 8080:80 nginx
```

Several operations occur behind the scenes.

**Step 1: Docker CLI Receives the Command**

The Docker CLI parses the command and sends a request to the Docker daemon.

**Step 2: Docker Daemon Processes the Request**

The daemon checks whether the requested image is available locally.

If the image is missing, Docker attempts to retrieve it from a configured registry.

**Step 3: Image Preparation**

Docker prepares the image layers and creates a writable container layer.

**Step 4: Container Configuration**

The container configuration is prepared, including:

- Filesystem configuration.
- Environment variables.
- Network settings.
- Port mappings.
- Process execution settings.
- Resource restrictions, if configured.

**Step 5: Runtime Invocation**

The container runtime is invoked to create the container execution environment.

**Step 6: Kernel Isolation Setup**

Linux kernel features are configured to isolate the container's processes and resources.

These can include:

- PID namespace.
- Network namespace.
- Mount namespace.
- IPC namespace.
- UTS namespace.
- User namespace.
- cgroups.

**Step 7: Application Execution**

The configured application process starts inside the container.

**Step 8: Container Management**

Docker tracks the container and provides commands to inspect, stop, restart, and remove it.

#### Understanding the Container Lifecycle

A container typically moves through several lifecycle states.

| State | Description |
|---|---|
| Created | Container has been created but not started |
| Running | Container's main process is executing |
| Paused | Container processes are temporarily frozen |
| Restarting | Container is being restarted |
| Exited | Container's main process has stopped |
| Dead | Container could not be properly removed or is in an unrecoverable state |

A simplified lifecycle looks like this:

```text
       Create
          |
          v
       Created
          |
        Start
          |
          v
       Running
       /  |  \
      /   |   \
  Pause  Stop  Restart
    |      |      |
    v      v      v
 Paused  Exited  Running
    |
  Unpause
    |
    v
 Running
```

The container's lifecycle is closely related to its main process.

When the main process exits, the container normally transitions to the exited state.

A container can remain in the exited state until it is explicitly removed.

#### Understanding Container Image Layers

Container images are usually built using multiple filesystem layers.

Each instruction in a Dockerfile can create an additional layer, although not every instruction creates a filesystem layer.

For example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y nginx

COPY index.html /var/www/html/index.html

CMD ["nginx", "-g", "daemon off;"]
```

The resulting image contains filesystem changes associated with the base image, package installation, and copied application files.

Important concepts:

- **Read-only Layers:** Image layers are normally immutable.
- **Layer Reuse:** Multiple images can share identical layers.
- **Copy-on-Write:** Containers receive a writable layer above their image layers when using a copy-on-write storage driver.
- **Image Caching:** Docker can reuse previously built layers when the build instructions and their dependencies have not changed.
- **Writable Container Layer:** Changes made inside a container's writable layer normally disappear when that container is removed.

For persistent data, volumes or bind mounts should be used instead of relying on the container writable layer.

---

### Understanding Container Isolation

Container isolation is the mechanism that separates applications and their execution environments from the host system and from other containers.

Linux provides several kernel features that make this possible.

Unlike virtual machines, containers do not normally have separate kernels. Instead, they rely on the host kernel to isolate processes, filesystems, network resources, and other system resources.

#### Why Container Isolation Is Necessary

Without proper isolation, applications running on the same host could:

- Inspect processes belonging to other applications.
- Access files they should not be able to modify.
- Consume excessive system resources.
- Interfere with network configurations.
- Access sensitive kernel interfaces.
- Perform unauthorized operations.

Container isolation reduces these risks by restricting what a process can see, access, and control.

However, container isolation is not automatically equivalent to a complete security boundary. Its strength depends on kernel configuration, runtime settings, capabilities, security profiles, and the privileges granted to the container.

#### 1. Linux Namespaces

**Namespaces** isolate the system resources visible to processes.

A process inside a namespace receives a restricted view of certain system resources.

Linux supports several namespace types.

| Namespace | Purpose |
|---|---|
| PID | Isolates process ID visibility |
| NET | Isolates network interfaces, routes, and network-related resources |
| MNT | Isolates mount points and filesystem mount views |
| UTS | Isolates hostname and domain name |
| IPC | Isolates inter-process communication resources |
| USER | Isolates user and group ID mappings |
| CGROUP | Isolates the cgroup hierarchy view |
| TIME | Isolates certain system clock views |

**PID Namespace**

PID namespaces provide separate process ID spaces.

A process inside a container may see itself as PID 1, while the same process has a different PID on the host.

For example:

```text
Host Process Namespace
----------------------
PID 1    systemd
PID 850  dockerd
PID 1200 container process

Container PID Namespace
-----------------------
PID 1    application
PID 2    worker process
```

The container's PID 1 is not necessarily PID 1 on the host.

**Network Namespace**

Network namespaces isolate networking resources.

A network namespace can have its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- Firewall rules.
- Network sockets.
- Network namespace-specific network configuration.

This allows multiple containers to use independent network configurations.

**Mount Namespace**

Mount namespaces isolate the mount points visible to processes.

A container can have its own filesystem view without exposing every host mount point.

**UTS Namespace**

UTS namespaces allow containers to have separate hostnames and domain names.

**IPC Namespace**

IPC namespaces isolate inter-process communication resources such as System V IPC objects and POSIX message queues.

**User Namespace**

User namespaces allow user and group IDs inside a namespace to map to different IDs outside that namespace.

This can help run processes as root inside a container without granting them the same host-level identity.

However, user namespace configuration and support depend on the runtime and host configuration.

**Inspecting Namespaces**

Linux provides the `lsns` command to list namespaces.

```bash
lsns
```

To inspect the namespaces associated with a process:

```bash
lsns -p <PID>
```

You can also inspect namespace references through `/proc`:

```bash
ls -l /proc/<PID>/ns/
```

For example:

```bash
ls -l /proc/self/ns/
```

This displays the namespace references associated with the current process.

#### 2. Control Groups (cgroups)

**Control Groups**, commonly called **cgroups**, are a Linux kernel feature used to organize processes and control their resource consumption.

Namespaces control resource visibility, while cgroups control and account for resource usage.

Cgroups can manage resources such as:

- CPU time.
- Memory.
- Block I/O.
- Process counts.
- Other supported kernel resources.

For example, a container can be restricted to a maximum memory allocation and a limited amount of CPU usage.

**Cgroup Versions**

Linux supports two major cgroup implementations:

- **cgroups v1:** Uses multiple separate hierarchies for different resource controllers.
- **cgroups v2:** Uses a unified hierarchy with a more consistent resource management model.

Modern Linux distributions commonly use cgroups v2, although support and configuration depend on the system.

**Inspecting cgroups**

To inspect the cgroup configuration of the current process:

```bash
cat /proc/self/cgroup
```

To inspect available cgroup information:

```bash
mount | grep cgroup
```

On a cgroups v2 system, the unified hierarchy is commonly mounted at:

```bash
/sys/fs/cgroup
```

You can inspect the available controllers with:

```bash
cat /sys/fs/cgroup/cgroup.controllers
```

**Common cgroup Resource Controllers**

| Controller | Purpose |
|---|---|
| cpu | Controls CPU resource allocation |
| memory | Controls memory usage |
| io | Controls block I/O usage |
| pids | Limits the number of processes |
| cpuset | Controls CPU and memory node placement |

The exact controllers available depend on the kernel and host configuration.

#### 3. Linux Capabilities

Traditionally, Linux privileges were broadly divided into privileged root operations and unprivileged user operations.

Linux capabilities divide many root privileges into smaller units.

This allows applications to receive only the permissions they actually need.

Examples include:

| Capability | Purpose |
|---|---|
| CAP_NET_ADMIN | Allows network administration operations |
| CAP_NET_RAW | Allows use of raw and packet sockets |
| CAP_SYS_ADMIN | Grants a broad set of system administration privileges |
| CAP_CHOWN | Allows changing file ownership |
| CAP_SETUID | Allows changing process user IDs |
| CAP_DAC_OVERRIDE | Bypasses certain discretionary file permission checks |

Containers can run with a reduced set of capabilities.

For example, a container that does not need to modify network interfaces should generally not receive `CAP_NET_ADMIN`.

**Inspecting Process Capabilities**

You can inspect capability information through:

```bash
cat /proc/self/status | grep Cap
```

The output includes fields such as:

- CapInh
- CapPrm
- CapEff
- CapBnd
- CapAmb

These represent different capability sets associated with the process.

For more detailed capability information, Linux provides:

```bash
capsh --print
```

The `capsh` command may need to be installed separately.

#### 4. Seccomp

**Seccomp**, short for Secure Computing Mode, is a Linux kernel security feature that restricts the system calls a process can make.

Applications interact with the kernel through system calls.

Examples include:

- `read()`
- `write()`
- `openat()`
- `socket()`
- `execve()`
- `mount()`

A process generally does not need unrestricted access to every available system call.

Seccomp allows a process to use filters that restrict or control system call behavior.

Container runtimes can apply seccomp profiles to reduce the available system call surface.

For example, Docker supports seccomp security profiles that restrict certain system calls by default.

**Why Seccomp Is Important**

- Reduces the attack surface.
- Restricts unnecessary kernel operations.
- Helps limit the impact of application vulnerabilities.
- Provides additional protection beyond process namespaces.

Seccomp does not replace namespaces, capabilities, or other security controls. It works alongside them.

#### 5. Linux Security Modules (LSM)

Linux Security Modules provide a framework for implementing additional security policies in the kernel.

Common LSM-based security systems include:

- AppArmor
- SELinux

**AppArmor**

AppArmor uses application-specific security profiles to restrict access to files, capabilities, and other system resources.

**SELinux**

SELinux provides mandatory access control using security labels and policies.

These systems can restrict container processes even when ordinary Unix permissions would otherwise allow access.

The available security framework depends on the Linux distribution and kernel configuration.

#### 6. Filesystem Isolation

Containers typically receive their own filesystem view.

This allows an application to access its required files without automatically seeing the entire host filesystem.

Container filesystems commonly use layered storage technologies such as OverlayFS.

A simplified structure looks like this:

```text
+--------------------------------+
| Container Writable Layer       |
+--------------------------------+
| Image Layer 3                  |
+--------------------------------+
| Image Layer 2                  |
+--------------------------------+
| Image Layer 1                  |
+--------------------------------+
| Base Image                     |
+--------------------------------+
```

Image layers are normally read-only, while the container receives a writable layer.

This approach allows multiple containers to share image layers while maintaining separate writable changes.

However, filesystem isolation can be weakened by mounting sensitive host directories into a container.

For example:

```bash
docker run -v /:/host ubuntu
```

This mounts the host root filesystem inside the container.

Such access can expose sensitive files and potentially allow dangerous modifications, depending on mount permissions and container privileges.

Host filesystem mounts should therefore be limited to the directories an application actually needs.

#### 7. Network Isolation

Containers can use separate network namespaces to maintain independent networking configurations.

A container may receive:

- A private IP address.
- Its own virtual network interface.
- Independent routing information.
- Separate network sockets.
- Network connectivity through a virtual bridge.

Docker commonly creates virtual Ethernet pairs connecting container network namespaces to host networking infrastructure.

A simplified example:

```text
+-----------------------------+
|          Host               |
|                             |
|       Docker Bridge         |
|         172.17.0.1          |
|              |              |
|       +------+              |
|       |                     |
|    veth Interface           |
|       |                     |
+-------|---------------------+
        |
        |
+-------|---------------------+
|       |  Container           |
|       v                      |
|   eth0                       |
|   172.17.0.2                 |
|                              |
|   Application                |
+------------------------------+
```

The exact network architecture depends on the selected network driver.

Network isolation helps separate container traffic, but exposed ports, shared networks, host networking, and firewall rules can change the effective security boundary.

#### 8. Combining Isolation Mechanisms

Container security depends on multiple mechanisms working together.

| Mechanism | Main Responsibility |
|---|---|
| Namespaces | Isolate resource visibility |
| cgroups | Control resource usage |
| Capabilities | Restrict privileged operations |
| Seccomp | Restrict system calls |
| AppArmor / SELinux | Enforce additional access control |
| Filesystem isolation | Restrict filesystem visibility and access |
| Network namespaces | Isolate network resources |

No single mechanism provides complete container security.

A properly configured container environment combines these technologies according to the application's requirements.

#### Understanding Container Isolation Limitations

Containers provide useful isolation, but they are not identical to virtual machines.

Important limitations include:

- **Shared Kernel:** All ordinary Linux containers on a host depend on the same kernel.
- **Kernel Vulnerabilities:** A kernel vulnerability may affect multiple containers and the host.
- **Privileged Containers:** Privileged execution can significantly weaken isolation.
- **Host Mounts:** Mounting sensitive host directories can expose host resources.
- **Excessive Capabilities:** Unnecessary capabilities increase the potential impact of a compromise.
- **Runtime Vulnerabilities:** Container engines and runtimes can introduce security risks.
- **Resource Exhaustion:** Without proper resource limits, one container may consume resources needed by others.

#### Container Isolation Best Practices

Follow these practices when running containers:

1. Run applications as non-root users whenever possible.
2. Avoid using privileged containers unless absolutely necessary.
3. Remove unnecessary Linux capabilities.
4. Use appropriate seccomp and AppArmor or SELinux profiles.
5. Limit CPU and memory consumption.
6. Avoid mounting sensitive host directories.
7. Use read-only filesystems when practical.
8. Keep the host kernel and container runtime updated.
9. Use trusted container images.
10. Avoid exposing unnecessary network ports.
11. Store secrets securely instead of embedding them in images.
12. Monitor container processes, logs, and resource consumption.

Container isolation is a combination of kernel features, runtime configuration, and operational security practices. Understanding these mechanisms is essential for deploying containers safely in production environments.


---

## Introduction to Docker

### Understanding Docker

### Understanding Docker Architecture

### Installing and Configuring Docker

### Working with the Docker CLI

---

## Docker Images

### Understanding Docker Images

### Finding and Downloading Images

### Inspecting Docker Images

### Building Images with Dockerfile

### Managing and Removing Images

---

## Docker Containers

### Understanding Container Lifecycle

### Creating and Running Containers

### Listing and Inspecting Containers

### Starting, Stopping, and Restarting Containers

### Executing Commands Inside Containers

### Viewing Container Logs

### Removing Containers

---

## Docker Storage and Volumes

### Understanding Container Storage

### Working with Bind Mounts

### Managing Docker Volumes

### Understanding Storage Drivers

---

## Docker Networking

### Understanding Container Networking

### Working with Docker Network Drivers

### Creating and Managing Docker Networks

### Publishing Container Ports

### Inspecting Container Network Connectivity

---

## Container Runtime and Standards

### Understanding Container Runtimes

### Understanding containerd and runc

### Understanding OCI Standards

### Understanding the Container Runtime Lifecycle

---

## Linux Container Isolation Technologies

### Understanding Linux Namespaces

### Understanding Control Groups (cgroups)

### Understanding Capabilities

### Understanding Seccomp and Security Profiles

---

## Resource Limits and Container Management

### Understanding Resource Limits

### Managing CPU Resources

### Managing Memory Resources

### Managing Process Limits with ulimits

### Inspecting Container Resource Usage

---

## Docker Compose

### Understanding Docker Compose

### Writing Compose Files

### Managing Multi-Container Applications

### Managing Compose Services and Networks

---

## Container Security and Best Practices

### Understanding Container Security Risks

### Managing Container Privileges

### Securing Docker Images and Containers

### Applying Containerization Best Practices

---

## Practical Exercises

---

**Goal:**

<p align="right">
  <a href="../Day-14/README.md">← Day 14</a>
  &nbsp; | &nbsp;
  <a href="#day-15--containerization">Back to top ↑</a>
</p>
