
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

**Docker** is an open-source platform that allows developers and system administrators to build, package, distribute, and run applications inside containers.

Docker simplifies application deployment by packaging applications and their dependencies into portable container images. These images can be distributed through container registries and executed on systems that provide a compatible container runtime.

Docker uses operating system-level virtualization to isolate applications while sharing the host operating system's kernel.

#### Why Docker Was Created

Deploying applications across different environments has traditionally introduced several challenges.

For example:

- An application works on a developer's machine but fails on a production server.
- Different applications require incompatible dependency versions.
- Installing and configuring application dependencies takes considerable time.
- Moving applications between servers requires repeating configuration steps.
- Managing multiple application environments becomes difficult.
- Scaling applications requires additional deployment and configuration work.

Docker helps address these problems by packaging applications and their dependencies into standardized images.

Instead of manually recreating an application environment on every server, administrators can distribute an image and create containers from it.

#### What Docker Provides

Docker provides several capabilities for managing containerized applications.

**1. Image Building**

Docker allows developers to create custom container images using Dockerfiles.

A Dockerfile describes the instructions required to build an image.

**2. Image Distribution**

Docker images can be stored in registries and downloaded to different systems.

**3. Container Management**

Docker provides commands for creating, starting, stopping, restarting, inspecting, and removing containers.

**4. Networking**

Docker provides networking capabilities that allow containers to communicate with one another and with external systems.

**5. Persistent Storage**

Docker supports volumes and bind mounts for storing data outside the container's writable layer.

**6. Resource Management**

Docker can apply resource constraints such as CPU and memory limits to containers.

**7. Application Isolation**

Docker uses Linux kernel features such as namespaces, cgroups, capabilities, and security profiles to isolate container workloads.

#### Docker Components

A typical Docker environment contains several important components.

| Component | Description |
|---|---|
| Docker CLI | Command-line interface used to interact with Docker |
| Docker Daemon | Background service responsible for managing Docker resources |
| Docker API | Interface through which clients communicate with the Docker daemon |
| Docker Images | Templates used to create containers |
| Docker Containers | Isolated application environments created from images |
| Docker Networks | Networking resources used by containers |
| Docker Volumes | Persistent storage resources managed by Docker |
| Docker Registry | Service used to store and distribute images |

These components work together to provide a complete container management platform.

#### Docker Images and Containers

Understanding the difference between images and containers is essential when working with Docker.

**Docker Image**

An image is a read-only template containing the filesystem and metadata required to run an application.

Images can include:

- Application binaries.
- Runtime environments.
- Shared libraries.
- Configuration files.
- Application dependencies.
- Startup instructions.

**Docker Container**

A container is an instance created from an image.

A container can be running, stopped, paused, or removed.

For example:

```bash
docker pull nginx
```

This downloads the Nginx image from a configured registry.

You can create and start a container using:

```bash
docker run -d --name web-server nginx
```

You can create multiple containers from the same image:

```bash
docker run -d --name web-1 nginx

docker run -d --name web-2 nginx

docker run -d --name web-3 nginx
```

Each container has its own writable layer and runtime configuration, while the underlying image layers can be shared.

#### Docker Use Cases

Docker is used in many areas of software development and infrastructure management.

**Application Development**

Developers can run applications with consistent dependencies without installing every component directly on their systems.

**Microservices**

Individual application services can run in separate containers and communicate through network interfaces.

**Continuous Integration and Continuous Deployment**

CI/CD systems can use containers to provide reproducible build and testing environments.

**Database Environments**

Databases can run in containers when persistent storage, backups, and security are configured properly.

**Testing and Experimentation**

Containers provide temporary environments for testing software, Linux commands, and system configurations.

**Cloud Deployment**

Docker images can be deployed across compatible cloud infrastructure and container platforms.

#### Docker Editions and Related Tools

Docker provides several products and components.

| Product or Component | Description |
|---|---|
| Docker Engine | Core technology for building and running containers |
| Docker CLI | Command-line interface for Docker Engine |
| Docker Desktop | Desktop application that provides a Docker development environment |
| Docker Hub | Public image registry and repository service |
| Docker Compose | Tool for defining and managing multi-container applications |
| Docker Buildx | Extended build interface supporting advanced image-building workflows |

Docker Engine is commonly installed directly on Linux servers.

Docker Desktop is primarily designed for desktop development environments and includes additional components such as a graphical interface and integrated tooling.

#### Docker vs. Other Container Tools

Docker is not the only tool available for managing containers.

| Tool | Main Purpose |
|---|---|
| Docker | Building, distributing, and managing containers |
| Podman | Daemonless container management |
| containerd | Managing container lifecycle operations |
| runc | Low-level container execution |
| LXC | Operating-system-level containers |
| Kubernetes | Orchestrating containerized applications |

These tools have different responsibilities and are not always direct alternatives.

For example, Docker Engine commonly uses containerd and runc internally.

---

### Understanding Docker Architecture

Docker uses a client-server architecture in which the Docker client communicates with the Docker daemon through the Docker API.

The Docker daemon manages Docker objects such as images, containers, networks, and volumes.

Understanding this architecture helps explain what happens internally when Docker commands are executed.

#### Docker Client

The **Docker Client** is the interface used to interact with Docker.

The most common client is the `docker` command-line program.

Examples:

```bash
docker images

docker ps

docker pull nginx

docker run nginx
```

When you execute these commands, the Docker CLI sends requests to a Docker daemon.

The client and daemon do not necessarily need to run on the same machine. A Docker client can communicate with a remote daemon when remote access is configured securely.

#### Docker Daemon

The **Docker Daemon**, known as `dockerd`, is the background service responsible for managing Docker resources.

Its responsibilities include:

- Managing container lifecycle operations.
- Managing images.
- Managing networks.
- Managing volumes.
- Processing Docker API requests.
- Coordinating container creation and execution.
- Managing interactions with containerd.

On a typical Linux installation, Docker Engine runs as a systemd service.

You can inspect its status using:

```bash
systemctl status docker
```

You can start or stop it using:

```bash
sudo systemctl start docker

sudo systemctl stop docker
```

You can enable it to start automatically during boot:

```bash
sudo systemctl enable docker
```

#### Docker API

The Docker API provides the interface through which clients communicate with the Docker daemon.

The API supports operations such as:

- Creating containers.
- Starting and stopping containers.
- Managing images.
- Managing networks.
- Managing volumes.
- Inspecting Docker resources.

By default, Docker Engine on many Linux installations exposes a Unix socket:

```bash
/var/run/docker.sock
```

This socket is commonly used by the Docker CLI to communicate with the daemon.

You can inspect it using:

```bash
ls -l /var/run/docker.sock
```

**Security Warning:**

Access to the Docker daemon is highly privileged.

A user who can control a rootful Docker daemon can often obtain effective root-level access to the host system.

Therefore, membership in the `docker` group should be treated as a privileged administrative permission.

Do not expose the Docker API over an unsecured TCP connection.

#### containerd

**containerd** is a high-level container runtime responsible for managing container lifecycle operations.

Docker Engine commonly uses containerd to coordinate operations such as:

- Managing container lifecycle.
- Managing image content.
- Managing filesystem snapshots.
- Coordinating container execution.
- Managing runtime tasks.

containerd is designed to provide core container functionality independently of Docker's command-line interface.

#### runc

**runc** is a low-level container runtime that implements the Open Container Initiative (OCI) runtime specification.

It is responsible for creating and starting container processes according to the supplied runtime configuration.

Its responsibilities can include:

- Setting up namespaces.
- Configuring cgroups.
- Configuring mounts.
- Applying process settings.
- Setting capabilities.
- Applying security restrictions.
- Starting the container's initial process.

runc typically creates the container process and then exits. The container process continues running under the management of the surrounding runtime infrastructure.

#### Docker Architecture Overview

The main components interact approximately as follows:

```text
+------------------------------------+
|           Docker Client            |
|                                    |
|             docker CLI             |
+------------------------------------+
                  |
                  |
              Docker API
                  |
                  v
+------------------------------------+
|           Docker Daemon            |
|                                    |
|              dockerd               |
+------------------------------------+
                  |
                  v
+------------------------------------+
|             containerd             |
+------------------------------------+
                  |
                  v
+------------------------------------+
|                runc                |
+------------------------------------+
                  |
                  v
+------------------------------------+
|             Linux Kernel           |
|                                    |
|  Namespaces | cgroups | Seccomp    |
+------------------------------------+
                  |
                  v
+------------------------------------+
|          Running Container         |
+------------------------------------+
```

This is a simplified view of a typical Docker Engine installation. Additional components, such as containerd shims, snapshotters, networking drivers, and plugins, may participate in the actual execution process.

#### What Happens When You Run a Docker Command?

Consider this command:

```bash
docker run -d --name web-server -p 8080:80 nginx
```

The following operations take place.

**Step 1: Docker CLI Receives the Command**

The Docker CLI parses the command and prepares a request.

**Step 2: Docker API Communication**

The CLI sends the request to the Docker daemon through the Docker API.

**Step 3: Image Verification**

The daemon checks whether the requested `nginx` image is available locally.

If the image is unavailable, Docker attempts to download it from a configured registry.

**Step 4: Container Creation**

Docker prepares the container configuration and creates a writable layer above the image layers.

**Step 5: Runtime Configuration**

The container runtime prepares the execution environment, including filesystem mounts, networking, namespaces, and resource restrictions.

**Step 6: Container Execution**

The runtime starts the container's main process.

**Step 7: Network Configuration**

Docker configures the requested port mapping so that traffic arriving at host port `8080` can reach container port `80`.

**Step 8: Container Management**

Docker tracks the container and makes it available for inspection and lifecycle operations.

#### Docker Socket and Remote Management

Docker clients communicate with Docker Engine through an endpoint.

A common local endpoint is:

```bash
unix:///var/run/docker.sock
```

You can inspect Docker's configured context:

```bash
docker context ls
```

The current context can be inspected using:

```bash
docker context show
```

Docker contexts allow clients to communicate with different Docker endpoints.

For example, administrators can configure separate contexts for local and remote Docker environments.

Remote Docker access should use secure transport and properly configured authentication.

Avoid exposing an unauthenticated Docker API on a public network.

#### Docker Architecture and Security

Docker's architecture introduces several security considerations.

**Docker Daemon Privileges**

A rootful Docker daemon normally runs with root privileges.

**Docker Socket Access**

Access to the Docker socket can provide extensive control over the host.

**Remote API Exposure**

An unsecured remote API can allow unauthorized users to control Docker resources.

**Container Privileges**

Containers with excessive privileges may weaken isolation.

**Runtime Security**

Docker, containerd, runc, and the Linux kernel should be kept updated.

Understanding these risks is important before deploying Docker on production systems.

---

### Installing and Configuring Docker

Docker Engine can be installed on several Linux distributions.

The installation process differs depending on the distribution and its package management system.

For production environments, it is generally preferable to use Docker's official installation documentation and repository instructions for the exact distribution and release.

#### System Requirements

Before installing Docker, verify that your system meets the requirements.

Common requirements include:

- A supported Linux distribution.
- A compatible Linux kernel.
- A supported CPU architecture.
- Administrative privileges.
- Sufficient disk space.
- Network access to package repositories.
- Required kernel features and filesystem support.

You can inspect your operating system using:

```bash
cat /etc/os-release
```

Check the kernel version:

```bash
uname -r
```

Check the CPU architecture:

```bash
uname -m
```

Check available disk space:

```bash
df -h
```

Check available memory:

```bash
free -h
```

#### Installing Docker on Ubuntu and Debian

On Ubuntu and Debian, Docker can be installed through Docker's official APT repository.

**Step 1: Remove Conflicting Packages**

Some distributions may include older or alternative container packages.

Before installing Docker Engine, check whether conflicting packages are installed.

```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
    dpkg -s "$pkg" >/dev/null 2>&1 && echo "$pkg is installed"
done
```

Do not remove packages automatically without checking whether existing workloads depend on them.

**Step 2: Update Package Information**

```bash
sudo apt update
```

**Step 3: Install Required Packages**

```bash
sudo apt install ca-certificates curl
```

**Step 4: Add Docker's Official Repository Key**

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

For Debian, replace the repository URL with Docker's Debian repository URL.

**Step 5: Configure the Docker Repository**

For Ubuntu:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

For Debian, use:

```text
https://download.docker.com/linux/debian
```

**Step 6: Update Package Information**

```bash
sudo apt update
```

**Step 7: Install Docker Engine and Plugins**

```bash
sudo apt install docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```

**Step 8: Verify Installation**

```bash
docker --version

sudo docker version
```

Check the Docker service:

```bash
sudo systemctl status docker
```

The exact installation steps and supported distribution releases should be verified against Docker's official documentation.

#### Installing Docker on Fedora

Fedora systems commonly use DNF.

**Step 1: Remove Conflicting Packages**

Check for existing container packages before replacing or removing them.

**Step 2: Install Repository Management Tools**

```bash
sudo dnf -y install dnf-plugins-core
```

**Step 3: Add Docker's Official Repository**

```bash
sudo dnf config-manager --add-repo \
    https://download.docker.com/linux/fedora/docker-ce.repo
```

**Step 4: Install Docker Packages**

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```

**Step 5: Start Docker**

```bash
sudo systemctl start docker
```

**Step 6: Enable Docker at Boot**

```bash
sudo systemctl enable docker
```

**Step 7: Verify the Installation**

```bash
sudo docker version

sudo systemctl status docker
```

Package availability can vary depending on the Fedora release and repository support.

#### Installing Docker on Arch Linux

Arch Linux provides Docker through its package repositories.

Update the system and install Docker:

```bash
sudo pacman -Syu docker docker-compose
```

Start the Docker service:

```bash
sudo systemctl start docker
```

Enable Docker during system startup:

```bash
sudo systemctl enable docker
```

Verify the installation:

```bash
sudo docker version

sudo systemctl status docker
```

Package names and available plugins may vary depending on the current Arch repositories.

#### Starting and Managing the Docker Service

On systems using systemd, Docker Engine is generally managed through `systemctl`.

Start Docker:

```bash
sudo systemctl start docker
```

Stop Docker:

```bash
sudo systemctl stop docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Enable Docker during boot:

```bash
sudo systemctl enable docker
```

Disable automatic startup:

```bash
sudo systemctl disable docker
```

Check service status:

```bash
sudo systemctl status docker
```

Reload systemd configuration when required:

```bash
sudo systemctl daemon-reload
```

Note that `daemon-reload` reloads systemd unit definitions. It does not automatically restart Docker.

#### Running Docker Without sudo

By default, many Linux installations require root privileges or `sudo` to communicate with a rootful Docker daemon.

For example:

```bash
sudo docker ps
```

Docker can also be configured to allow a user to run commands without repeatedly using `sudo`.

First, create the Docker group if it does not exist:

```bash
sudo groupadd docker
```

Add the current user to the group:

```bash
sudo usermod -aG docker "$USER"
```

Apply the new group membership by logging out and logging back in.

Alternatively, start a new shell with the updated group membership:

```bash
newgrp docker
```

Verify group membership:

```bash
groups
```

Test Docker access:

```bash
docker ps
```

**Important Security Warning:**

Membership in the `docker` group grants highly privileged access to a rootful Docker daemon.

A user with Docker daemon access can often obtain root-level access to the host.

Do not treat the Docker group as an ordinary unprivileged user group.

If this level of privilege is unacceptable, consider alternatives such as rootless Docker or Podman.

#### Understanding Docker Rootless Mode

Rootless Docker allows Docker Engine and its containers to run without a root-owned daemon.

It uses user namespaces and other Linux features to reduce the privileges required to operate containers.

Advantages include:

- Reduced dependency on a rootful Docker daemon.
- Improved separation between container workloads and host privileges.
- Reduced impact of certain container security problems.

However, rootless Docker has some limitations.

For example:

- Some networking configurations behave differently.
- Certain storage drivers may not be available.
- Resource management depends on cgroup configuration.
- Some privileged operations are unavailable.

Rootless mode should be configured according to Docker's official documentation and the capabilities of the host system.

#### Verifying the Docker Installation

After installing Docker, run the following commands.

Check the Docker version:

```bash
docker --version
```

Display client and server information:

```bash
sudo docker version
```

Display detailed Docker environment information:

```bash
sudo docker info
```

Run a test container:

```bash
sudo docker run hello-world
```

This command:

1. Requests the `hello-world` image.
2. Downloads the image if it is unavailable locally.
3. Creates a container.
4. Executes the test program.
5. Displays a confirmation message.
6. Exits after the program finishes.

Check the downloaded image:

```bash
sudo docker images
```

Check the container:

```bash
sudo docker ps -a
```

#### Configuring Docker

Docker Engine supports configuration through a JSON configuration file.

On many Linux installations, the daemon configuration file is:

```bash
/etc/docker/daemon.json
```

Create the directory and configuration file if necessary:

```bash
sudo mkdir -p /etc/docker

sudo nano /etc/docker/daemon.json
```

Example configuration:

```json
{
  "log-driver": "local",
  "data-root": "/var/lib/docker",
  "live-restore": true
}
```

The settings above represent common daemon configuration options.

**Understanding the Configuration Options**

| Option | Description |
|---|---|
| log-driver | Defines the default container logging driver |
| data-root | Defines the directory used for Docker-managed data |
| live-restore | Allows containers to continue running when the daemon becomes unavailable during certain daemon operations |

The default Docker data directory on many Linux installations is:

```bash
/var/lib/docker
```

Changing `data-root` requires planning and proper migration of existing Docker data. It should not be changed casually on a system with existing containers and images.

**Validate the Configuration**

Use Docker's daemon validation command:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

If the configuration is valid, Docker reports successful validation.

**Restart Docker**

```bash
sudo systemctl restart docker
```

Check the service:

```bash
sudo systemctl status docker
```

Inspect Docker daemon logs:

```bash
sudo journalctl -u docker
```

For recent logs:

```bash
sudo journalctl -u docker -n 50
```

For real-time monitoring:

```bash
sudo journalctl -u docker -f
```

#### Understanding Docker Logging

Docker captures the standard output and standard error streams of container processes.

You can inspect container logs using:

```bash
docker logs <container>
```

Follow logs continuously:

```bash
docker logs -f <container>
```

Display the latest lines:

```bash
docker logs --tail 50 <container>
```

Display timestamps:

```bash
docker logs -t <container>
```

The available logging behavior depends on the configured logging driver.

For example, the `local` logging driver provides Docker-managed local log storage and rotation behavior.

The `json-file` driver is also commonly used.

Inspect the logging configuration:

```bash
docker info | grep -i "Logging Driver"
```

---

### Working with the Docker CLI

The **Docker Command-Line Interface (CLI)** is the primary command-line tool used to interact with Docker Engine.

The `docker` command allows administrators and developers to manage images, containers, networks, volumes, plugins, and other Docker resources.

#### Understanding Docker CLI Syntax

The general Docker command structure is:

```bash
docker [OPTIONS] COMMAND [ARG...]
```

A command can contain:

- Global options.
- A management command.
- A subcommand.
- Command-specific options.
- Arguments.

For example:

```bash
docker container ls -a
```

In this command:

- `docker` invokes the Docker CLI.
- `container` identifies the management object.
- `ls` lists containers.
- `-a` includes stopped containers.

Docker also provides shorter legacy command forms.

For example:

```bash
docker ps -a
```

This is equivalent to:

```bash
docker container ls -a
```

#### Getting Help with Docker

Docker provides built-in help for commands and subcommands.

Display general help:

```bash
docker --help
```

Display help for a specific command:

```bash
docker run --help
```

Display container management help:

```bash
docker container --help
```

Display image management help:

```bash
docker image --help
```

Display version information:

```bash
docker version
```

Display detailed system information:

```bash
docker info
```

These commands are useful when learning unfamiliar Docker options.

#### Working with Docker Images

The Docker CLI provides several commands for managing images.

**Download an Image**

```bash
docker pull nginx
```

Download a specific image tag:

```bash
docker pull nginx:alpine
```

**List Images**

```bash
docker images
```

Or:

```bash
docker image ls
```

**Inspect an Image**

```bash
docker image inspect nginx
```

**Display Image History**

```bash
docker history nginx
```

**Remove an Image**

```bash
docker rmi nginx
```

Or:

```bash
docker image rm nginx
```

An image cannot normally be removed while it is referenced by existing containers unless the relevant references are removed first.

#### Working with Docker Containers

Docker provides commands for managing container lifecycle operations.

**Create and Run a Container**

```bash
docker run nginx
```

Run a container in detached mode:

```bash
docker run -d nginx
```

Assign a custom name:

```bash
docker run -d --name web-server nginx
```

**List Running Containers**

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Or:

```bash
docker container ls -a
```

**Stop a Container**

```bash
docker stop web-server
```

**Start a Stopped Container**

```bash
docker start web-server
```

**Restart a Container**

```bash
docker restart web-server
```

**Pause a Container**

```bash
docker pause web-server
```

**Unpause a Container**

```bash
docker unpause web-server
```

**Remove a Container**

```bash
docker rm web-server
```

To remove a running container, it must normally be stopped first.

The `-f` option can force removal by stopping a running container:

```bash
docker rm -f web-server
```

Use this option carefully because it terminates the container.

#### Running Interactive Containers

Containers can be started interactively.

For example:

```bash
docker run -it ubuntu bash
```

The options mean:

- `-i`: Keep standard input open.
- `-t`: Allocate a pseudo-terminal.

This command starts an Ubuntu container and opens a Bash shell.

You can execute Linux commands inside it:

```bash
cat /etc/os-release

whoami

uname -a

exit
```

When the main process exits, the container normally stops.

#### Running Containers in Detached Mode

Detached mode allows a container to run in the background.

Example:

```bash
docker run -d --name web-server nginx
```

The `-d` option starts the container without attaching the terminal to its main process.

You can inspect it using:

```bash
docker ps
```

View its logs:

```bash
docker logs web-server
```

Stop it:

```bash
docker stop web-server
```

#### Publishing Container Ports

Containers can expose application ports to the host.

For example:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx
```

This maps host port `8080` to container port `80`.

You can access the application through:

```text
http://localhost:8080
```

The general syntax is:

```bash
-p HOST_PORT:CONTAINER_PORT
```

You can also bind a published port to a specific host IP:

```bash
docker run -d \
  --name web-server \
  -p 127.0.0.1:8080:80 \
  nginx
```

This binds the published port to the host's loopback address.

By default, publishing a port without specifying a host IP commonly makes it accessible through the host's network interfaces, subject to firewall and networking configuration.

#### Executing Commands Inside Containers

The `docker exec` command allows commands to be executed inside an existing running container.

For example:

```bash
docker exec web-server nginx -v
```

Open an interactive shell:

```bash
docker exec -it web-server bash
```

Some minimal images do not include Bash. In such cases, use:

```bash
docker exec -it web-server sh
```

Execute a command as a specific user:

```bash
docker exec -u 1000:1000 web-server id
```

The command runs inside the container without replacing the container's main process.

#### Inspecting Containers

The `docker inspect` command displays detailed information about Docker resources.

Inspect a container:

```bash
docker inspect web-server
```

Extract its IP address:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-server
```

Inspect its configured environment:

```bash
docker inspect -f '{{json .Config.Env}}' web-server
```

Inspect its mounted filesystems:

```bash
docker inspect -f '{{json .Mounts}}' web-server
```

Inspect its state:

```bash
docker inspect -f '{{.State.Status}}' web-server
```

The output is formatted as JSON and can be filtered using Go template expressions.

#### Monitoring Container Resource Usage

Docker provides commands for inspecting container resource consumption.

Display live CPU, memory, network, and block I/O statistics:

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats web-server
```

Display a one-time statistics snapshot:

```bash
docker stats --no-stream
```

These statistics help identify containers that consume excessive system resources.

#### Viewing Container Logs

The `docker logs` command displays the standard output and standard error streams captured from a container.

Examples:

```bash
docker logs web-server

docker logs -f web-server

docker logs --tail 100 web-server

docker logs --since 10m web-server

docker logs -t web-server
```

These options help monitor applications and investigate failures.

#### Managing Docker Networks

Docker CLI provides commands for creating and inspecting networks.

List networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect bridge
```

Create a network:

```bash
docker network create app-network
```

Connect a container to a network:

```bash
docker network connect app-network web-server
```

Disconnect a container:

```bash
docker network disconnect app-network web-server
```

Remove a network:

```bash
docker network rm app-network
```

Docker networking is discussed in detail in the Docker Networking section.

#### Managing Docker Volumes

Docker volumes provide persistent storage for containerized applications.

List volumes:

```bash
docker volume ls
```

Create a volume:

```bash
docker volume create app-data
```

Inspect a volume:

```bash
docker volume inspect app-data
```

Remove a volume:

```bash
docker volume rm app-data
```

Volume management and persistent storage are discussed in the Docker Storage and Volumes section.

#### Cleaning Up Unused Docker Resources

Docker provides commands for removing unused resources.

Remove stopped containers:

```bash
docker container prune
```

Remove unused networks:

```bash
docker network prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused volumes:

```bash
docker volume prune
```

Remove multiple categories of unused resources:

```bash
docker system prune
```

Display Docker disk usage:

```bash
docker system df
```

**Important:**

Cleanup commands can permanently remove data and resources.

For example, removing volumes may delete persistent application data.

Before using cleanup commands on a production system, inspect the resources and verify that they are no longer needed.

#### Working with Docker Contexts

Docker contexts allow users to manage connections to different Docker endpoints.

List available contexts:

```bash
docker context ls
```

Display the current context:

```bash
docker context show
```

Inspect a context:

```bash
docker context inspect default
```

Switch to another context:

```bash
docker context use <context-name>
```

Return to the default context:

```bash
docker context use default
```

Contexts are particularly useful when managing multiple Docker environments.

#### Useful Docker CLI Command Reference

| Command | Description |
|---|---|
| `docker --help` | Display general help |
| `docker version` | Display client and server versions |
| `docker info` | Display Docker environment information |
| `docker pull` | Download an image |
| `docker images` | List local images |
| `docker build` | Build an image |
| `docker run` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker start` | Start a stopped container |
| `docker stop` | Stop a running container |
| `docker restart` | Restart a container |
| `docker exec` | Execute a command in a running container |
| `docker logs` | Display container logs |
| `docker inspect` | Display detailed resource information |
| `docker stats` | Monitor container resource usage |
| `docker rm` | Remove a container |
| `docker rmi` | Remove an image |
| `docker network ls` | List Docker networks |
| `docker volume ls` | List Docker volumes |
| `docker system df` | Display Docker disk usage |

#### Docker CLI Best Practices

Follow these practices when using Docker CLI:

1. Use descriptive names for containers and other Docker resources.
2. Prefer explicit image tags instead of relying on `latest`.
3. Inspect images before running unfamiliar software.
4. Avoid running containers with unnecessary privileges.
5. Use resource limits for workloads with predictable requirements.
6. Use volumes or bind mounts for persistent data.
7. Monitor container logs and resource consumption.
8. Remove unused resources carefully.
9. Avoid exposing the Docker API without proper authentication and encryption.
10. Treat Docker daemon access as a privileged permission.
11. Use Docker contexts carefully when working with remote environments.
12. Keep Docker Engine and its related components updated.

Docker CLI provides the foundation for day-to-day container administration. Understanding its commands and architecture makes it easier to build, deploy, inspect, and troubleshoot containerized applications.

---


## Docker Images

Docker Images are the foundation of containerized applications. They provide the filesystem, application code, dependencies, libraries, configuration files, and metadata required to create and run containers.

Understanding how Docker Images work is essential for building, deploying, distributing, and maintaining containerized applications. In this section, we will explore how images are structured, how to find and download them, how to inspect their contents and metadata, how to build custom images using Dockerfiles, and how to manage image storage.

### Understanding Docker Images

#### What Is a Docker Image?

A Docker Image is a read-only template used to create Docker containers. It contains everything required to start an application, including:

- Application source code or executable files.
- Required libraries and dependencies.
- A base filesystem.
- Runtime environments.
- Configuration files.
- Environment variables.
- Default commands and entrypoints.
- Metadata describing the image.

An image provides the initial filesystem and configuration for a container. When Docker creates a container from an image, it adds a writable container layer on top of the image's read-only layers.

For example, an image containing an Nginx web server may include:

- A Linux-based filesystem.
- The Nginx executable.
- Nginx configuration files.
- Required system libraries.
- Default startup instructions.
- Metadata describing exposed ports and the default command.

You can create multiple containers from the same image without duplicating the original image layers.

#### Docker Images vs. Docker Containers

Images and containers are closely related, but they serve different purposes.

| Docker Image | Docker Container |
|---|---|
| Read-only template. | Running or stopped instance of an image. |
| Used to create containers. | Executes an application or process. |
| Contains application files and dependencies. | Uses the image filesystem with a writable layer. |
| Can be shared through registries. | Usually exists on a specific Docker host. |
| Changes require building or obtaining another image. | Its writable layer can change during execution. |
| Can be used to create multiple containers. | Represents one particular container instance. |

For example, the following command creates a container from the Nginx image:

```bash
docker run -d --name web-server nginx
```

In this example:

- `docker run` creates and starts a container.
- `-d` runs it in detached mode.
- `--name web-server` assigns a name.
- `nginx` specifies the image.

The image is the template, while `web-server` is the container created from that template.

You can list images and containers separately:

```bash
docker image ls
docker container ls
docker container ls -a
```

The first command lists local images, the second lists running containers, and the third lists all containers, including stopped ones.

#### Understanding Docker Image Layers

Docker Images are built using a layered filesystem.

Each image consists of multiple read-only layers stacked on top of one another. These layers represent filesystem changes introduced during image construction.

For example, consider an image built with the following instructions:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y nginx

COPY index.html /var/www/html/index.html

CMD ["nginx", "-g", "daemon off;"]
```

Docker creates filesystem layers from instructions that modify the image filesystem.

Conceptually, the image contains:

1. The base Ubuntu filesystem.
2. A layer containing package metadata changes.
3. A layer containing the installed Nginx files.
4. A layer containing the copied application file.
5. Image configuration describing the default command.

Not every Dockerfile instruction creates a filesystem layer. Instructions such as `CMD`, `ENTRYPOINT`, `ENV`, and `EXPOSE` generally modify image configuration rather than creating filesystem layers.

The exact internal representation is more complex, but this model is useful for understanding image construction.

**Benefits of Image Layers:**

- **Reusability:** Multiple images can share common layers.
- **Storage Efficiency:** Shared layers do not need to be stored repeatedly within the same image store.
- **Faster Builds:** Docker can reuse unchanged build steps through its build cache.
- **Faster Distribution:** Only missing layers usually need to be downloaded.
- **Version Management:** Different image versions can reuse existing layers.

#### Understanding Layer Caching

Docker uses a build cache to avoid repeating instructions whose inputs have not changed.

For example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

If you modify only `app.py`, Docker can generally reuse the cached layers for:

- The base image.
- The working directory.
- The dependency file.
- The installed Python packages.

Docker then rebuilds the layers affected by the changed application files.

However, if `requirements.txt` changes, the dependency installation step must be executed again.

This is why Dockerfile instruction order matters.

A common best practice is to copy dependency files and install dependencies before copying frequently modified application source code.

**Important:** Cache reuse depends on the instruction, its inputs, the build context, and the builder's cache rules. Build arguments, external resources, and other changing inputs can also affect cache validity.

#### Understanding Image Tags and Digests

Docker uses tags and digests to identify image versions.

A tag is a human-readable label associated with an image.

For example:

```text
nginx:latest
nginx:1.27
nginx:stable
ubuntu:24.04
python:3.12-slim
```

The general image reference format is:

```text
[REGISTRY[:PORT]/][NAMESPACE/]REPOSITORY[:TAG]
```

Examples:

```text
nginx:latest
ubuntu:24.04
python:3.12-slim
docker.io/library/nginx:latest
ghcr.io/owner/application:v1.0.0
```

If you omit the registry, Docker normally uses Docker Hub. If you omit the tag, Docker uses `latest`.

A tag is a mutable reference. It can point to a different image after an image publisher updates it.

A digest identifies a specific image manifest or image index by its content hash.

Example:

```text
nginx@sha256:<digest>
```

You can use a digest when you need a more precise and reproducible image reference.

**Important:** The `latest` tag does not necessarily represent the newest stable or production-ready release. It is simply a tag named `latest`.

For production environments, prefer explicitly selected versions and, when stronger reproducibility is required, verified digests.

#### Understanding Multi-Architecture Images

Docker Images can support different CPU architectures and operating systems.

Common architectures include:

- `amd64`: 64-bit x86 processors.
- `arm64`: 64-bit ARM processors.
- `arm/v7`: 32-bit ARM processors.

A registry may provide a multi-platform image index, sometimes called a manifest list, that references different platform-specific image manifests.

For example:

```bash
docker pull nginx
```

Docker normally selects a compatible platform for the current environment.

You can inspect the platforms supported by an image using:

```bash
docker buildx imagetools inspect nginx
```

You can also request a specific platform:

```bash
docker pull --platform linux/arm64 nginx
```

When building multi-platform images, Docker Buildx provides platform-aware build capabilities.

This is particularly useful when building applications for different environments, such as:

- AMD64 Linux servers.
- ARM64 cloud instances.
- Raspberry Pi devices.
- Apple Silicon development machines.

**Important:** Pulling an image for another architecture does not guarantee that its binaries can run natively on your current machine. Emulation or a compatible execution environment may be required.

### Finding and Downloading Images

Docker Images are commonly distributed through container registries.

A registry stores and distributes images so developers and administrators can download and share them.

#### Understanding Docker Registries

A Docker Registry is a service that stores container images and makes them available to Docker clients.

Common registries include:

- **Docker Hub:** The default public registry for many Docker images.
- **GitHub Container Registry (GHCR):** A registry integrated with GitHub.
- **Amazon Elastic Container Registry (ECR):** A managed registry provided by AWS.
- **Google Artifact Registry:** A managed registry provided by Google Cloud.
- **Azure Container Registry (ACR):** A managed registry provided by Microsoft Azure.
- **Private Registries:** Registries hosted and managed by organizations.

A registry organizes images into repositories.

For example:

```text
docker.io/library/nginx:latest
```

This reference contains:

- Registry: `docker.io`
- Namespace: `library`
- Repository: `nginx`
- Tag: `latest`

The `library` namespace is commonly used for official Docker Hub images.

A private registry may use a custom hostname and port:

```text
registry.example.com:5000/myapp:1.0
```

#### Finding Images on Docker Hub

Docker Hub is one of the most widely used public container registries.

Website:

https://hub.docker.com/

You can search for images using the Docker CLI:

```bash
docker search nginx
```

This command searches Docker Hub for repositories matching `nginx`.

You can also search for other applications:

```bash
docker search ubuntu
docker search redis
docker search mysql
docker search python
```

To limit the number of results:

```bash
docker search --limit 10 nginx
```

To display only results marked as official:

```bash
docker search --filter is-official=true nginx
```

To search for automated builds:

```bash
docker search --filter is-automated=true nginx
```

The Docker CLI search functionality is more limited than the Docker Hub website. For detailed information, inspect the repository page directly.

When selecting an image, consider:

- Whether it is an official or trusted publisher image.
- Whether the image is actively maintained.
- The available version tags.
- The supported architectures.
- The image size.
- Its security and vulnerability information.
- Its documentation and configuration requirements.
- Whether it is appropriate for production use.

**Security Note:** An image being publicly available or marked as official does not automatically guarantee that it is free from vulnerabilities. Always evaluate image provenance, maintenance, and security.

#### Downloading Images with docker pull

The `docker pull` command downloads an image from a registry to the local Docker image store.

Syntax:

```bash
docker pull [OPTIONS] IMAGE[:TAG|@DIGEST]
```

Download the latest-tagged Nginx image:

```bash
docker pull nginx
```

Download a specific Nginx version:

```bash
docker pull nginx:1.27
```

Download Ubuntu:

```bash
docker pull ubuntu:24.04
```

Download a Python image:

```bash
docker pull python:3.12-slim
```

Download Redis:

```bash
docker pull redis:7
```

Download from a specific registry:

```bash
docker pull ghcr.io/owner/application:v1.0.0
```

During the download, Docker retrieves the required image metadata and layers.

If some layers already exist locally, Docker can reuse them instead of downloading them again.

After downloading an image, verify that it is available locally:

```bash
docker image ls
```

You can also inspect a specific repository and tag:

```bash
docker image ls nginx
```

#### Downloading Images for a Specific Platform

Sometimes you need to download an image for a platform different from your current machine.

Use the `--platform` option:

```bash
docker pull --platform linux/amd64 nginx
```

Another example:

```bash
docker pull --platform linux/arm64 ubuntu:24.04
```

You can inspect your machine's architecture using:

```bash
uname -m
```

You can also inspect Docker's platform information:

```bash
docker info
```

Platform selection is useful when preparing images for deployment to different hardware architectures.

#### Working with Private Registries

Some organizations store their images in private registries.

To authenticate with a registry, use:

```bash
docker login
```

For a specific registry:

```bash
docker login registry.example.com
```

Docker prompts for the required authentication information.

For automated environments, you can use a username and an access token:

```bash
docker login registry.example.com -u USERNAME
```

The CLI prompts for the password or token.

Avoid putting passwords or tokens directly into shell commands because they may be exposed through shell history or process information.

After authentication, download a private image:

```bash
docker pull registry.example.com/team/application:1.0
```

To log out:

```bash
docker logout registry.example.com
```

**Important Security Considerations:**

- Use access tokens with limited permissions.
- Avoid sharing registry credentials.
- Do not store passwords in Dockerfiles.
- Use secret-management mechanisms for CI/CD pipelines.
- Protect Docker credential files.
- Prefer short-lived credentials when supported.

#### Understanding Docker Image Naming

Image names follow a structured naming convention.

Examples:

```bash
docker pull ubuntu
docker pull ubuntu:24.04
docker pull library/nginx:latest
docker pull docker.io/library/redis:7
docker pull registry.example.com/backend/api:v2.0
```

When no registry is specified, Docker normally resolves the image reference through Docker Hub.

When no namespace is specified for a Docker Hub image, the default namespace is generally `library`.

When no tag is specified, Docker uses the `latest` tag.

These defaults make commands shorter, but explicit references are often easier to understand and reproduce.

### Inspecting Docker Images

Inspecting Docker Images helps administrators understand their metadata, configuration, layers, size, architecture, and other properties.

Docker provides several commands for examining images without creating containers.

#### Listing Local Images

Use `docker image ls` to list images available on the local machine.

```bash
docker image ls
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    a1b2c3d4e5f6   2 weeks ago    192MB
ubuntu       24.04     b2c3d4e5f6a1   3 weeks ago    78MB
redis        7         c3d4e5f6a1b2   1 month ago    117MB
```

The output contains:

- **REPOSITORY:** The image repository name.
- **TAG:** The image tag.
- **IMAGE ID:** The local image identifier.
- **CREATED:** The image creation time reported by Docker.
- **SIZE:** The image's reported local size.

You can use the shorter command:

```bash
docker images
```

It is an alias for the image listing command.

List all images, including intermediate images:

```bash
docker image ls -a
```

List only image IDs:

```bash
docker image ls -q
```

List dangling images:

```bash
docker image ls --filter dangling=true
```

A dangling image is an image that has no repository or tag reference. Dangling images can be created when an image is rebuilt and an older image reference is replaced.

**Important:** Dangling images are not necessarily useless. They may still be needed by existing containers or other workflows.

#### Inspecting Image Metadata

The `docker image inspect` command displays detailed metadata about an image.

Syntax:

```bash
docker image inspect IMAGE
```

Example:

```bash
docker image inspect nginx
```

The command returns JSON data containing information such as:

- Image ID.
- Repository tags.
- Repository digests.
- Creation timestamp.
- Architecture.
- Operating system.
- Image configuration.
- Environment variables.
- Default command.
- Entrypoint.
- Exposed ports.
- Working directory.
- User.
- Layer information.

You can inspect multiple images:

```bash
docker image inspect nginx ubuntu:24.04
```

The output can be large, so Docker supports formatted output using Go templates.

Display only the image ID:

```bash
docker image inspect --format '{{.Id}}' nginx
```

Display the image architecture:

```bash
docker image inspect --format '{{.Architecture}}' nginx
```

Display the operating system:

```bash
docker image inspect --format '{{.Os}}' nginx
```

Display the image creation time:

```bash
docker image inspect --format '{{.Created}}' nginx
```

Display environment variables:

```bash
docker image inspect --format '{{json .Config.Env}}' nginx
```

Display the default command:

```bash
docker image inspect --format '{{json .Config.Cmd}}' nginx
```

Display the entrypoint:

```bash
docker image inspect --format '{{json .Config.Entrypoint}}' nginx
```

Display exposed ports:

```bash
docker image inspect --format '{{json .Config.ExposedPorts}}' nginx
```

Display the working directory:

```bash
docker image inspect --format '{{.Config.WorkingDir}}' nginx
```

These commands are useful when troubleshooting application startup problems or understanding how an image is configured.

**Note:** Image configuration describes defaults inherited by containers. Container creation options can override some of these settings.

#### Understanding Image History

The `docker image history` command displays the history of image layers and build instructions.

Syntax:

```bash
docker image history IMAGE
```

Example:

```bash
docker image history nginx
```

The output commonly includes:

- Image layer identifier.
- Creation time.
- Creating instruction.
- Layer size.
- Additional metadata.

For example:

```text
IMAGE          CREATED        CREATED BY                  SIZE
a1b2c3d4e5f6   2 weeks ago    CMD ["nginx" "-g" ...]       0B
b2c3d4e5f6a1   2 weeks ago    COPY index.html ...          2kB
c3d4e5f6a1b2   2 weeks ago    RUN apt-get install ...      45MB
```

The exact output depends on the image and builder.

Display all history entries, including intermediate and empty layers:

```bash
docker image history --no-trunc nginx
```

Display only the commands and sizes:

```bash
docker image history --format '{{.CreatedBy}} {{.Size}}' nginx
```

This command is particularly useful for:

- Understanding how an image was built.
- Identifying large image layers.
- Investigating unnecessary build steps.
- Reviewing image construction history.

**Important:** Image history is not a complete or guaranteed reconstruction of the original Dockerfile. Build metadata may be missing, simplified, or unavailable.

#### Understanding Image Size

Image size is important because large images require more storage and may take longer to transfer.

List image sizes:

```bash
docker image ls
```

Inspect image disk usage:

```bash
docker system df
```

For more detailed information:

```bash
docker system df -v
```

The verbose output provides additional information about image, container, and volume storage.

Image size can be reduced by:

- Choosing smaller base images when appropriate.
- Removing unnecessary packages.
- Avoiding unnecessary files.
- Using `.dockerignore`.
- Combining related package-management operations.
- Using multi-stage builds.
- Avoiding unnecessary build dependencies in the final image.
- Cleaning package caches when appropriate.

**Important:** The image size shown by Docker is not necessarily equal to the amount of additional disk space consumed by that image. Images can share layers, and the actual storage cost depends on what is already present in the local image store.

#### Understanding Image Digests

Docker can display repository digests associated with an image.

Use:

```bash
docker image ls --digests
```

A digest generally has the following format:

```text
sha256:<64-character-hash>
```

Digests provide content-based identifiers for image manifests and related registry objects.

You can use a digest to pull a specific image reference:

```bash
docker pull nginx@sha256:<digest>
```

Replace the placeholder with an actual digest obtained from a trusted registry or image inspection process.

Digest-based references are useful when you need to ensure that deployments use a specific image artifact instead of relying on a mutable tag.

### Building Images with Dockerfile

Docker allows developers to create custom images using a file called `Dockerfile`.

A Dockerfile contains instructions that describe how an image should be constructed.

It defines the base image, application files, dependencies, configuration, and startup behavior.

#### What Is a Dockerfile?

A Dockerfile is a plain-text file containing a sequence of instructions used by Docker to build an image.

The conventional filename is:

```text
Dockerfile
```

A basic Dockerfile might look like this:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y nginx

COPY index.html /var/www/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Each instruction describes a specific part of the image.

A Dockerfile is typically stored in the application's project directory.

Example project structure:

```text
my-web-app/
├── Dockerfile
├── index.html
└── assets/
    └── style.css
```

#### Understanding the Docker Build Process

Docker builds images using a build context and a Dockerfile.

The build context is the set of files available to the builder during the build process.

For example:

```bash
docker build -t my-web-app:1.0 .
```

In this command:

- `docker build` starts the image build process.
- `-t my-web-app:1.0` assigns a repository name and tag.
- `.` specifies the current directory as the build context.

The build process generally follows these steps:

1. Docker reads the Dockerfile.
2. The build context is made available to the builder.
3. Docker processes Dockerfile instructions.
4. The builder executes instructions and creates filesystem changes when required.
5. Reusable build cache entries are used when possible.
6. Docker produces the resulting image.

The final image can then be used to create containers.

#### Understanding Important Dockerfile Instructions

Dockerfiles support several instructions that control how images are built.

**1. FROM**

The `FROM` instruction specifies the base image.

Syntax:

```dockerfile
FROM IMAGE[:TAG]
```

Example:

```dockerfile
FROM ubuntu:24.04
```

Another example:

```dockerfile
FROM python:3.12-slim
```

Every regular build stage generally begins with a `FROM` instruction.

A Dockerfile can contain multiple `FROM` instructions when using multi-stage builds.

**2. WORKDIR**

The `WORKDIR` instruction sets the working directory for subsequent instructions.

Syntax:

```dockerfile
WORKDIR /path
```

Example:

```dockerfile
WORKDIR /app
```

If the directory does not exist, Docker creates it.

Subsequent relative paths in instructions such as `RUN`, `COPY`, and `ADD` are interpreted relative to the working directory where applicable.

Using `WORKDIR` is generally clearer than repeatedly using `cd` inside shell commands.

**3. RUN**

The `RUN` instruction executes commands during image construction.

Syntax:

```dockerfile
RUN COMMAND
```

Example:

```dockerfile
RUN apt-get update && apt-get install -y nginx
```

Another example:

```dockerfile
RUN mkdir -p /app/logs
```

You can use multiple `RUN` instructions:

```dockerfile
RUN apt-get update

RUN apt-get install -y curl
```

However, combining related operations can reduce the number of filesystem layers and prevent package-manager cache files from remaining in the resulting layer.

For example:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Combining package installation and cache cleanup in the same instruction is important because deleting files in a later layer does not remove their contents from earlier image layers.

**4. COPY**

The `COPY` instruction copies files or directories from the build context into the image.

Syntax:

```dockerfile
COPY SOURCE DESTINATION
```

Example:

```dockerfile
COPY index.html /var/www/html/index.html
```

Copy an entire directory:

```dockerfile
COPY ./src /app/src
```

Copy multiple files:

```dockerfile
COPY package.json package-lock.json /app/
```

`COPY` is generally preferred when copying local application files into an image.

**5. ADD**

The `ADD` instruction also copies files into an image, but provides additional functionality.

Example:

```dockerfile
ADD application.tar.gz /app/
```

Depending on the source and format, Docker can automatically extract supported local archives.

`ADD` also supports remote URL sources in certain build configurations.

However, `COPY` is usually preferred for ordinary file copying because its behavior is more explicit.

Use `ADD` when its additional functionality is actually needed.

**6. ENV**

The `ENV` instruction defines environment variables in the image configuration.

Syntax:

```dockerfile
ENV VARIABLE=value
```

Example:

```dockerfile
ENV APP_ENV=production
ENV PORT=8080
```

Multiple variables can also be defined:

```dockerfile
ENV APP_ENV=production PORT=8080
```

These variables are available to subsequent build instructions and are inherited by containers created from the image unless overridden.

Do not use `ENV` to store passwords, API keys, or other secrets because image metadata and layers may expose them.

**7. ARG**

The `ARG` instruction defines build-time variables.

Syntax:

```dockerfile
ARG VARIABLE
```

Example:

```dockerfile
ARG APP_VERSION=1.0.0
```

You can override an argument during the build:

```bash
docker build --build-arg APP_VERSION=2.0.0 -t my-app:2.0.0 .
```

Build arguments are useful for parameterizing image construction.

Unlike `ENV`, an `ARG` variable is not automatically available in the final container environment.

However, build arguments are not secret storage. Their values may appear in build metadata, logs, or other artifacts. Use dedicated build secrets for sensitive information.

**8. EXPOSE**

The `EXPOSE` instruction documents the network port on which the application listens.

Example:

```dockerfile
EXPOSE 80
```

For TCP:

```dockerfile
EXPOSE 8080/tcp
```

For UDP:

```dockerfile
EXPOSE 53/udp
```

`EXPOSE` does not publish a port to the host.

To publish a port, use the `-p` option when creating a container:

```bash
docker run -d -p 8080:80 nginx
```

**9. CMD**

The `CMD` instruction defines the default command or arguments for a container.

Example using exec form:

```dockerfile
CMD ["python", "app.py"]
```

Another example:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Docker supports shell and exec forms.

Exec form is generally preferred for application startup commands because it avoids an additional shell process and usually provides better signal handling.

A Dockerfile should normally have only one effective `CMD` instruction. If multiple `CMD` instructions exist, the last one takes effect.

**10. ENTRYPOINT**

The `ENTRYPOINT` instruction defines the executable that runs when a container starts.

Example:

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

Unlike `CMD`, `ENTRYPOINT` is generally intended to define the main executable.

You can combine `ENTRYPOINT` and `CMD`:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

The resulting default command is:

```bash
python app.py
```

Arguments supplied when starting the container can replace the default `CMD` arguments.

**11. USER**

The `USER` instruction specifies the user used by subsequent `RUN` instructions and the default user for runtime commands.

Example:

```dockerfile
RUN useradd --create-home appuser

USER appuser
```

Using a non-root user is an important container security practice.

However, the application must have appropriate permissions to access its required files and directories.

**12. VOLUME**

The `VOLUME` instruction declares a mount point for persistent or externally managed data.

Example:

```dockerfile
VOLUME ["/var/lib/app"]
```

This declares a location intended for external storage.

It does not create a named volume with a specific name. Docker may create an anonymous volume when a container is created without an explicit mount for that location.

**13. LABEL**

The `LABEL` instruction adds metadata to an image.

Example:

```dockerfile
LABEL maintainer="DevOps Team"
LABEL version="1.0"
LABEL description="Example web application"
```

Labels are useful for identifying, organizing, and managing images.

You can inspect labels using:

```bash
docker image inspect --format '{{json .Config.Labels}}' my-app
```

**14. HEALTHCHECK**

The `HEALTHCHECK` instruction defines a command used to test whether a containerized application is healthy.

Example:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -f http://localhost/ || exit 1
```

Docker uses the result to report container health status.

A health check does not automatically restart an unhealthy container. Restart policies and health status are separate mechanisms.

The health-check command also requires the relevant executable to exist in the image.

**15. STOPSIGNAL**

The `STOPSIGNAL` instruction specifies the signal Docker sends to the container's main process when stopping it.

Example:

```dockerfile
STOPSIGNAL SIGTERM
```

`SIGTERM` is a common default for Linux containers.

Applications should handle termination signals correctly to allow graceful shutdown.

#### Building Your First Custom Docker Image

Let's build a simple Nginx image containing a custom HTML page.

First, create a project directory:

```bash
mkdir docker-web
cd docker-web
```

Create an HTML file:

```bash
nano index.html
```

Add the following content:

```html
<!DOCTYPE html>
<html>
<head>
    <title>RootBound Docker Lab</title>
</head>
<body>
    <h1>Welcome to RootBound!</h1>
    <p>This page is running inside a Docker container.</p>
</body>
</html>
```

Create a Dockerfile:

```bash
nano Dockerfile
```

Add the following instructions:

```dockerfile
FROM nginx:stable

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build the image:

```bash
docker build -t rootbound-web:1.0 .
```

Verify the image:

```bash
docker image ls
```

Run a container:

```bash
docker run -d \
    --name rootbound-web \
    -p 8080:80 \
    rootbound-web:1.0
```

Test the application:

```bash
curl http://localhost:8080
```

You should receive the HTML content created earlier.

You can also open the following address in a browser:

```text
http://localhost:8080
```

Inspect the image:

```bash
docker image inspect rootbound-web:1.0
```

Inspect the image history:

```bash
docker image history rootbound-web:1.0
```

Stop and remove the test container:

```bash
docker stop rootbound-web
docker rm rootbound-web
```

The image remains available after removing the container.

#### Understanding the Docker Build Context

The build context is the directory or set of files supplied to the Docker builder.

For example:

```bash
docker build -t my-app:1.0 .
```

The final `.` specifies the current directory as the build context.

Files inside the context can be referenced by `COPY` and local `ADD` instructions.

Files outside the build context cannot normally be copied using a relative path that escapes the context.

For example:

```dockerfile
COPY ../config.json /app/config.json
```

This is not a valid way to access a file outside the build context.

You should organize your project so that required build files are available within the selected context.

**Important:** A large build context can slow down builds and may accidentally include sensitive or unnecessary files.

#### Understanding .dockerignore

The `.dockerignore` file specifies files and directories that should be excluded from the build context.

It is placed in the root of the build context.

Example project:

```text
my-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── node_modules/
├── .git/
├── .env
└── src/
```

Example `.dockerignore`:

```text
node_modules/
.git/
.env
*.log
.DS_Store
```

This prevents matching files from being sent as part of the build context.

Benefits include:

- Smaller build contexts.
- Faster builds.
- Reduced unnecessary file transfers.
- Lower risk of accidentally including sensitive files.
- More predictable build behavior.

**Security Note:** Excluding `.env` from the build context does not replace proper secret management. Avoid copying credentials into image layers or embedding them in image metadata.

#### Understanding Multi-Stage Builds

Multi-stage builds allow you to use multiple build stages in a single Dockerfile.

They are useful when an application requires compilers, development tools, or build dependencies that should not be included in the final image.

Example:

```dockerfile
FROM golang:1.24 AS builder

WORKDIR /app

COPY . .

RUN go build -o application .

FROM debian:bookworm-slim

WORKDIR /app

COPY --from=builder /app/application /app/application

CMD ["/app/application"]
```

The first stage:

- Uses a Go development image.
- Copies the application source code.
- Compiles the application.

The second stage:

- Uses a smaller runtime image.
- Copies only the compiled application.
- Starts the application.

Build the image:

```bash
docker build -t my-go-app:1.0 .
```

You can also build a specific stage:

```bash
docker build --target builder -t my-go-app:builder .
```

Multi-stage builds provide several advantages:

- Smaller final images.
- Fewer unnecessary packages.
- Reduced attack surface.
- Separation of build and runtime dependencies.
- More efficient distribution.

**Important:** The final image must still contain all runtime libraries and files required by the application. A smaller image is not useful if the application cannot run correctly.

#### Improving Dockerfile Efficiency

A well-designed Dockerfile improves build performance, image size, security, and maintainability.

Consider the following example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser

USER appuser

CMD ["python", "app.py"]
```

This example follows several useful practices:

- Uses a relatively small base image.
- Copies dependency definitions before application source code.
- Separates dependency installation from frequently changing source files.
- Avoids retaining pip's download cache.
- Runs the application as a non-root user.

Additional best practices:

1. Prefer trusted and maintained base images.
2. Use explicit image tags or verified digests.
3. Use `.dockerignore`.
4. Avoid unnecessary packages and files.
5. Use multi-stage builds when appropriate.
6. Avoid embedding secrets in image layers.
7. Run applications as non-root users whenever possible.
8. Keep image construction instructions understandable.
9. Review image vulnerabilities regularly.
10. Rebuild images when important security updates become available.

#### Building Images with BuildKit and Buildx

Modern Docker builds commonly use BuildKit, an improved image-building backend.

BuildKit provides capabilities such as:

- More efficient build execution.
- Improved caching.
- Parallel execution of independent build steps.
- Build secrets.
- SSH forwarding.
- Multi-platform builds.
- Build cache export and import.

Docker Buildx provides an extended build interface.

Check Buildx:

```bash
docker buildx version
```

List available builders:

```bash
docker buildx ls
```

Build an image:

```bash
docker buildx build -t my-app:1.0 .
```

Build and load an image into the local Docker image store:

```bash
docker buildx build --load -t my-app:1.0 .
```

Build for multiple platforms:

```bash
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t my-app:1.0 \
    --push .
```

The `--push` option publishes the resulting image to a registry.

For multi-platform publishing, the builder must support the requested platforms. This may require emulation or native builder nodes.

**Important:** Buildx output behavior depends on the selected builder and output configuration. For example, a build using a non-default BuildKit driver may not automatically load the result into the local image store.

### Managing and Removing Images

Docker provides commands for tagging, saving, loading, pruning, and removing images.

Understanding image management is important for controlling disk usage and maintaining organized image repositories.

#### Tagging Docker Images

The `docker image tag` command creates another reference to an existing local image.

Syntax:

```bash
docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

Example:

```bash
docker image tag nginx:latest nginx:stable
```

You can now list the image references:

```bash
docker image ls nginx
```

Tag a custom image with another version:

```bash
docker image tag rootbound-web:1.0 rootbound-web:latest
```

Tag an image for a private registry:

```bash
docker image tag rootbound-web:1.0 \
    registry.example.com/team/rootbound-web:1.0
```

Tagging does not rebuild the image or create an independent copy of its filesystem layers. It creates another image reference to the same underlying image content.

This is useful when preparing images for publishing or managing different release references.

#### Pushing Images to a Registry

The `docker push` command uploads an image to a registry.

Syntax:

```bash
docker push IMAGE[:TAG]
```

Before pushing, make sure:

- The image has the correct registry and repository name.
- You are authenticated with the registry.
- You have permission to publish to the repository.
- The image has the intended tag.

Example:

```bash
docker login
```

Tag the image for Docker Hub:

```bash
docker image tag rootbound-web:1.0 \
    YOUR_DOCKERHUB_USERNAME/rootbound-web:1.0
```

Push the image:

```bash
docker push YOUR_DOCKERHUB_USERNAME/rootbound-web:1.0
```

You can then pull it from another Docker host:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/rootbound-web:1.0
```

Replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username.

For a private registry:

```bash
docker login registry.example.com
```

Tag the image:

```bash
docker image tag rootbound-web:1.0 \
    registry.example.com/team/rootbound-web:1.0
```

Push it:

```bash
docker push registry.example.com/team/rootbound-web:1.0
```

**Important:** Publishing an image makes it available according to the registry repository's visibility and access settings. Check that the image does not contain credentials, private keys, or confidential files before pushing it.

#### Removing a Specific Image

Use `docker image rm` to remove an image reference from the local image store.

Syntax:

```bash
docker image rm IMAGE
```

Example:

```bash
docker image rm nginx:latest
```

You can also use the image ID:

```bash
docker image rm IMAGE_ID
```

Remove multiple images:

```bash
docker image rm nginx ubuntu:24.04 redis:7
```

Docker may refuse to remove an image if it is referenced by existing containers.

In that case, inspect the containers using the image:

```bash
docker container ls -a
```

If the containers are no longer needed, remove them first:

```bash
docker container rm CONTAINER_NAME
```

Then remove the image:

```bash
docker image rm IMAGE_NAME
```

**Important:** Removing an image does not remove containers that were already created from it. Existing containers can continue using their image layers.

#### Understanding Forced Image Removal

Docker provides the `-f` or `--force` option:

```bash
docker image rm -f nginx:latest
```

Forced removal can remove an image reference even when it is associated with stopped containers.

However, this does not mean that all image data required by existing containers is immediately deleted.

Use forced removal carefully, especially on systems hosting important workloads.

#### Removing Dangling Images

Dangling images are images that are not currently associated with a repository or tag reference.

List dangling images:

```bash
docker image ls --filter dangling=true
```

Remove dangling images:

```bash
docker image prune
```

Docker asks for confirmation before removing eligible dangling images.

Skip the confirmation prompt:

```bash
docker image prune -f
```

This command is useful for reclaiming storage from unused image layers and references.

#### Removing Unused Images

To remove images that are not referenced by any existing container, use:

```bash
docker image prune -a
```

This removes unused images beyond only dangling images.

To avoid the confirmation prompt:

```bash
docker image prune -a -f
```

You can also apply filters.

For example, remove unused images older than 24 hours:

```bash
docker image prune -a --filter "until=24h"
```

**Important:** An image that is not currently used by a container may still be needed for a future deployment. Review cleanup targets before removing them.

#### Removing Images and Other Docker Resources

Docker also provides commands for cleaning up multiple types of unused resources.

Check current Docker disk usage:

```bash
docker system df
```

Display detailed usage:

```bash
docker system df -v
```

Remove unused resources:

```bash
docker system prune
```

This generally removes:

- Stopped containers.
- Unused networks.
- Dangling images.
- Build cache that is eligible for pruning.

To remove all unused images as well:

```bash
docker system prune -a
```

To include unused volumes:

```bash
docker system prune --volumes
```

**Warning:** Docker cleanup commands can permanently remove resources and data.

In particular, volumes may contain application databases, uploaded files, or other persistent data.

Do not run broad cleanup commands on production systems without first inspecting what will be removed and confirming that important data is backed up.

#### Saving Docker Images to a File

Docker can export an image into an archive file.

Use:

```bash
docker image save -o image-backup.tar nginx:latest
```

The `docker image save` command stores the image and its associated layers and tags in an archive.

You can save multiple images:

```bash
docker image save -o images.tar nginx:latest ubuntu:24.04 redis:7
```

This is useful when transferring images between machines without directly accessing a registry.

#### Loading Docker Images from a File

Use `docker image load` to import an image archive created with `docker image save`.

Example:

```bash
docker image load -i image-backup.tar
```

Verify that the image was imported:

```bash
docker image ls
```

The loaded image can then be used to create containers.

**Important:** `docker image save` and `docker image load` operate on images. They are different from `docker export` and `docker import`, which deal with container filesystem exports and do not preserve image metadata in the same way.

#### Exporting and Importing Images: Understanding the Difference

Docker provides two pairs of commands that are easy to confuse.

| Commands | Purpose |
|---|---|
| `docker image save` | Saves an image, including image layers and metadata. |
| `docker image load` | Loads a saved image archive. |
| `docker container export` | Exports a container's filesystem as a tar archive. |
| `docker image import` | Creates a new image from a filesystem archive. |

For normal image backup and transfer, use:

```bash
docker image save
docker image load
```

For exporting a container filesystem, use:

```bash
docker container export
```

For creating an image from a filesystem archive, use:

```bash
docker image import
```

These commands are not interchangeable.

#### Best Practices for Docker Image Management

Follow these practices to maintain clean, secure, and efficient Docker environments:

1. Use trusted and maintained base images.
2. Prefer explicit version tags instead of relying on `latest`.
3. Use image digests when deployment reproducibility requires exact artifacts.
4. Keep Dockerfiles organized and understandable.
5. Use `.dockerignore` to exclude unnecessary files.
6. Apply multi-stage builds when they reduce the final image size.
7. Avoid including development tools in production images.
8. Never store secrets inside Dockerfiles or image layers.
9. Inspect image metadata and build history when troubleshooting.
10. Remove unused images only after reviewing their dependencies.
11. Back up important images when registry access is unavailable or unreliable.
12. Scan images for vulnerabilities before deploying them.
13. Rebuild images to incorporate important security updates.
14. Use appropriate tags to organize image versions.
15. Verify image architecture and compatibility before deployment.

#### Common Docker Image Commands

| Command | Description |
|---|---|
| `docker image ls` | List local images. |
| `docker image pull IMAGE` | Download an image. |
| `docker image inspect IMAGE` | Display image metadata. |
| `docker image history IMAGE` | Display image history. |
| `docker image tag SOURCE TARGET` | Create another image reference. |
| `docker image push IMAGE` | Upload an image to a registry. |
| `docker image rm IMAGE` | Remove an image reference. |
| `docker image prune` | Remove dangling images. |
| `docker image prune -a` | Remove unused images. |
| `docker image save` | Save images to an archive. |
| `docker image load` | Load images from an archive. |
| `docker build -t NAME .` | Build an image from a Dockerfile. |
| `docker search TERM` | Search Docker Hub repositories. |
| `docker system df` | Display Docker disk usage. |
| `docker buildx imagetools inspect IMAGE` | Inspect image manifest and platform information. |

#### Summary

Docker Images provide the templates used to create containers. They contain application files, dependencies, configuration, and metadata, and are distributed through container registries.

Understanding image layers and caching helps improve build performance and storage efficiency. Registries make it possible to find, download, and publish images, while inspection commands provide valuable information about image configuration and history.

Dockerfiles allow developers to define repeatable image-building processes. By using appropriate base images, build instructions, multi-stage builds, and `.dockerignore`, it is possible to create smaller, more maintainable, and more secure images.

Finally, proper image management ensures that Docker environments remain organized, efficient, and reliable.

**Additional Resources:**

- Docker Images Documentation: https://docs.docker.com/get-started/docker-concepts/building-images/
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker Build Documentation: https://docs.docker.com/build/
- Docker Hub: https://hub.docker.com/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/image/
- Docker Buildx Documentation: https://docs.docker.com/build/buildx/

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
