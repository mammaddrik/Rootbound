
<p align="center">
  <img src="../../media/images/Linux/Day-15/image_01.png" alt="RootBound-Day-15">
</p>

# Day 15 — Containerization

## Table of Contents

- [Day 15 — Containerization](#day-15--containerization)
  - [Table of Contents](#table-of-contents)
  - [Containerization Fundamentals](#containerization-fundamentals)
    - [Understanding Containerization](#understanding-containerization)
      - [Why Containerization Is Important](#why-containerization-is-important)
      - [How Containerization Works](#how-containerization-works)
      - [Containerization vs. Traditional Application Deployment](#containerization-vs-traditional-application-deployment)
      - [Container Images and Containers](#container-images-and-containers)
      - [Benefits of Containerization](#benefits-of-containerization)
      - [Limitations of Containerization](#limitations-of-containerization)
      - [Common Containerization Technologies](#common-containerization-technologies)
      - [Common Containerization Use Cases](#common-containerization-use-cases)
    - [Understanding Containers and Virtual Machines](#understanding-containers-and-virtual-machines)
      - [Understanding Virtual Machines](#understanding-virtual-machines)
      - [Understanding Hypervisors](#understanding-hypervisors)
      - [Understanding Containers](#understanding-containers)
      - [Containers vs. Virtual Machines](#containers-vs-virtual-machines)
      - [When to Use Containers](#when-to-use-containers)
      - [When to Use Virtual Machines](#when-to-use-virtual-machines)
      - [Can Containers and Virtual Machines Work Together?](#can-containers-and-virtual-machines-work-together)
    - [Understanding Container Architecture](#understanding-container-architecture)
      - [Main Components of Container Architecture](#main-components-of-container-architecture)
      - [1. Container Images](#1-container-images)
      - [2. Container Runtime](#2-container-runtime)
      - [3. Container Engine](#3-container-engine)
      - [4. Container Registry](#4-container-registry)
      - [5. Host Operating System](#5-host-operating-system)
      - [6. Linux Kernel](#6-linux-kernel)
      - [How Docker Architecture Works](#how-docker-architecture-works)
      - [What Happens When a Container Starts?](#what-happens-when-a-container-starts)
      - [Understanding the Container Lifecycle](#understanding-the-container-lifecycle)
      - [Understanding Container Image Layers](#understanding-container-image-layers)
    - [Understanding Container Isolation](#understanding-container-isolation)
      - [Why Container Isolation Is Necessary](#why-container-isolation-is-necessary)
      - [1. Linux Namespaces](#1-linux-namespaces)
      - [2. Control Groups (cgroups)](#2-control-groups-cgroups)
      - [3. Linux Capabilities](#3-linux-capabilities)
      - [4. Seccomp](#4-seccomp)
      - [5. Linux Security Modules (LSM)](#5-linux-security-modules-lsm)
      - [6. Filesystem Isolation](#6-filesystem-isolation)
      - [7. Network Isolation](#7-network-isolation)
      - [8. Combining Isolation Mechanisms](#8-combining-isolation-mechanisms)
      - [Understanding Container Isolation Limitations](#understanding-container-isolation-limitations)
      - [Container Isolation Best Practices](#container-isolation-best-practices)
  - [Introduction to Docker](#introduction-to-docker)
    - [Understanding Docker](#understanding-docker)
      - [Why Docker Was Created](#why-docker-was-created)
      - [What Docker Provides](#what-docker-provides)
      - [Docker Components](#docker-components)
      - [Docker Images and Containers](#docker-images-and-containers)
      - [Docker Use Cases](#docker-use-cases)
      - [Docker Editions and Related Tools](#docker-editions-and-related-tools)
      - [Docker vs. Other Container Tools](#docker-vs-other-container-tools)
    - [Understanding Docker Architecture](#understanding-docker-architecture)
      - [Docker Client](#docker-client)
      - [Docker Daemon](#docker-daemon)
      - [Docker API](#docker-api)
      - [containerd](#containerd)
      - [runc](#runc)
      - [Docker Architecture Overview](#docker-architecture-overview)
      - [What Happens When You Run a Docker Command?](#what-happens-when-you-run-a-docker-command)
      - [Docker Socket and Remote Management](#docker-socket-and-remote-management)
      - [Docker Architecture and Security](#docker-architecture-and-security)
    - [Installing and Configuring Docker](#installing-and-configuring-docker)
      - [System Requirements](#system-requirements)
      - [Installing Docker on Ubuntu and Debian](#installing-docker-on-ubuntu-and-debian)
      - [Installing Docker on Fedora](#installing-docker-on-fedora)
      - [Installing Docker on Arch Linux](#installing-docker-on-arch-linux)
      - [Starting and Managing the Docker Service](#starting-and-managing-the-docker-service)
      - [Running Docker Without sudo](#running-docker-without-sudo)
      - [Understanding Docker Rootless Mode](#understanding-docker-rootless-mode)
      - [Verifying the Docker Installation](#verifying-the-docker-installation)
      - [Configuring Docker](#configuring-docker)
      - [Understanding Docker Logging](#understanding-docker-logging)
    - [Working with the Docker CLI](#working-with-the-docker-cli)
      - [Understanding Docker CLI Syntax](#understanding-docker-cli-syntax)
      - [Getting Help with Docker](#getting-help-with-docker)
      - [Working with Docker Images](#working-with-docker-images)
      - [Working with Docker Containers](#working-with-docker-containers)
      - [Running Interactive Containers](#running-interactive-containers)
      - [Running Containers in Detached Mode](#running-containers-in-detached-mode)
      - [Publishing Container Ports](#publishing-container-ports)
      - [Executing Commands Inside Containers](#executing-commands-inside-containers)
      - [Inspecting Containers](#inspecting-containers)
      - [Monitoring Container Resource Usage](#monitoring-container-resource-usage)
      - [Viewing Container Logs](#viewing-container-logs)
      - [Managing Docker Networks](#managing-docker-networks)
      - [Managing Docker Volumes](#managing-docker-volumes)
      - [Cleaning Up Unused Docker Resources](#cleaning-up-unused-docker-resources)
      - [Working with Docker Contexts](#working-with-docker-contexts)
      - [Useful Docker CLI Command Reference](#useful-docker-cli-command-reference)
      - [Docker CLI Best Practices](#docker-cli-best-practices)
  - [Docker Images](#docker-images)
    - [Understanding Docker Images](#understanding-docker-images)
      - [What Is a Docker Image?](#what-is-a-docker-image)
      - [Docker Images vs. Docker Containers](#docker-images-vs-docker-containers)
      - [Understanding Docker Image Layers](#understanding-docker-image-layers)
      - [Understanding Layer Caching](#understanding-layer-caching)
      - [Understanding Image Tags and Digests](#understanding-image-tags-and-digests)
      - [Understanding Multi-Architecture Images](#understanding-multi-architecture-images)
    - [Finding and Downloading Images](#finding-and-downloading-images)
      - [Understanding Docker Registries](#understanding-docker-registries)
      - [Finding Images on Docker Hub](#finding-images-on-docker-hub)
      - [Downloading Images with docker pull](#downloading-images-with-docker-pull)
      - [Downloading Images for a Specific Platform](#downloading-images-for-a-specific-platform)
      - [Working with Private Registries](#working-with-private-registries)
      - [Understanding Docker Image Naming](#understanding-docker-image-naming)
    - [Inspecting Docker Images](#inspecting-docker-images)
      - [Listing Local Images](#listing-local-images)
      - [Inspecting Image Metadata](#inspecting-image-metadata)
      - [Understanding Image History](#understanding-image-history)
      - [Understanding Image Size](#understanding-image-size)
      - [Understanding Image Digests](#understanding-image-digests)
    - [Building Images with Dockerfile](#building-images-with-dockerfile)
      - [What Is a Dockerfile?](#what-is-a-dockerfile)
      - [Understanding the Docker Build Process](#understanding-the-docker-build-process)
      - [Understanding Important Dockerfile Instructions](#understanding-important-dockerfile-instructions)
      - [Building Your First Custom Docker Image](#building-your-first-custom-docker-image)
      - [Understanding the Docker Build Context](#understanding-the-docker-build-context)
      - [Understanding .dockerignore](#understanding-dockerignore)
      - [Understanding Multi-Stage Builds](#understanding-multi-stage-builds)
      - [Improving Dockerfile Efficiency](#improving-dockerfile-efficiency)
      - [Building Images with BuildKit and Buildx](#building-images-with-buildkit-and-buildx)
    - [Managing and Removing Images](#managing-and-removing-images)
      - [Tagging Docker Images](#tagging-docker-images)
      - [Pushing Images to a Registry](#pushing-images-to-a-registry)
      - [Removing a Specific Image](#removing-a-specific-image)
      - [Understanding Forced Image Removal](#understanding-forced-image-removal)
      - [Removing Dangling Images](#removing-dangling-images)
      - [Removing Unused Images](#removing-unused-images)
      - [Removing Images and Other Docker Resources](#removing-images-and-other-docker-resources)
      - [Saving Docker Images to a File](#saving-docker-images-to-a-file)
      - [Loading Docker Images from a File](#loading-docker-images-from-a-file)
      - [Exporting and Importing Images: Understanding the Difference](#exporting-and-importing-images-understanding-the-difference)
      - [Best Practices for Docker Image Management](#best-practices-for-docker-image-management)
      - [Common Docker Image Commands](#common-docker-image-commands)
      - [Summary](#summary)
  - [Docker Containers](#docker-containers)
    - [Understanding Container Lifecycle](#understanding-container-lifecycle)
      - [What Is a Docker Container?](#what-is-a-docker-container)
      - [Understanding Containers and Images](#understanding-containers-and-images)
      - [Understanding Container States](#understanding-container-states)
      - [Understanding the Container Lifecycle](#understanding-the-container-lifecycle-1)
      - [Understanding the Main Process](#understanding-the-main-process)
      - [Understanding PID 1 Inside Containers](#understanding-pid-1-inside-containers)
      - [Understanding Container Isolation](#understanding-container-isolation-1)
    - [Creating and Running Containers](#creating-and-running-containers)
      - [Understanding docker run](#understanding-docker-run)
      - [Running Containers in Detached Mode](#running-containers-in-detached-mode-1)
      - [Running Containers in Interactive Mode](#running-containers-in-interactive-mode)
      - [Running Containers with Custom Names](#running-containers-with-custom-names)
      - [Running Containers with Port Mapping](#running-containers-with-port-mapping)
      - [Running Containers with Environment Variables](#running-containers-with-environment-variables)
      - [Running Containers with Volume Mounts](#running-containers-with-volume-mounts)
      - [Running Containers with Resource Limits](#running-containers-with-resource-limits)
      - [Understanding docker create](#understanding-docker-create)
      - [Running Containers with Restart Policies](#running-containers-with-restart-policies)
      - [Running Containers with a Specific User](#running-containers-with-a-specific-user)
      - [Running Containers with a Read-Only Filesystem](#running-containers-with-a-read-only-filesystem)
    - [Listing and Inspecting Containers](#listing-and-inspecting-containers)
      - [Listing Running Containers](#listing-running-containers)
      - [Listing All Containers](#listing-all-containers)
      - [Filtering Containers](#filtering-containers)
      - [Displaying Container IDs and Names](#displaying-container-ids-and-names)
      - [Inspecting Container Details](#inspecting-container-details)
      - [Checking Container Processes](#checking-container-processes)
      - [Monitoring Container Resource Usage](#monitoring-container-resource-usage-1)
      - [Inspecting Container Changes](#inspecting-container-changes)
    - [Starting, Stopping, and Restarting Containers](#starting-stopping-and-restarting-containers)
      - [Starting a Container](#starting-a-container)
      - [Stopping a Container](#stopping-a-container)
      - [Understanding Graceful Shutdown](#understanding-graceful-shutdown)
      - [Killing a Container](#killing-a-container)
      - [Restarting a Container](#restarting-a-container)
      - [Pausing and Unpausing Containers](#pausing-and-unpausing-containers)
      - [Understanding Container Exit Codes](#understanding-container-exit-codes)
    - [Executing Commands Inside Containers](#executing-commands-inside-containers-1)
      - [Understanding docker exec](#understanding-docker-exec)
      - [Opening an Interactive Shell](#opening-an-interactive-shell)
      - [Executing Commands as a Different User](#executing-commands-as-a-different-user)
      - [Setting Environment Variables for Executed Commands](#setting-environment-variables-for-executed-commands)
      - [Setting a Working Directory](#setting-a-working-directory)
      - [Running Background Commands](#running-background-commands)
      - [Inspecting Processes Inside a Container](#inspecting-processes-inside-a-container)
      - [Understanding docker exec vs. docker attach](#understanding-docker-exec-vs-docker-attach)
    - [Viewing Container Logs](#viewing-container-logs-1)
      - [Understanding Container Logging](#understanding-container-logging)
      - [Displaying Container Logs](#displaying-container-logs)
      - [Following Logs in Real Time](#following-logs-in-real-time)
      - [Displaying Recent Log Entries](#displaying-recent-log-entries)
      - [Displaying Logs with Timestamps](#displaying-logs-with-timestamps)
      - [Filtering Logs by Time](#filtering-logs-by-time)
      - [Searching Container Logs](#searching-container-logs)
      - [Understanding Docker Logging Drivers](#understanding-docker-logging-drivers)
      - [Configuring Log Rotation](#configuring-log-rotation)
      - [Understanding Limitations of docker logs](#understanding-limitations-of-docker-logs)
    - [Removing Containers](#removing-containers)
      - [Removing a Stopped Container](#removing-a-stopped-container)
      - [Removing a Running Container](#removing-a-running-container)
      - [Removing Containers Automatically](#removing-containers-automatically)
      - [Removing All Stopped Containers](#removing-all-stopped-containers)
      - [Removing All Containers](#removing-all-containers)
      - [Removing Containers with Volumes](#removing-containers-with-volumes)
      - [Understanding Container Removal and Data Persistence](#understanding-container-removal-and-data-persistence)
      - [Understanding Container Cleanup Commands](#understanding-container-cleanup-commands)
      - [Best Practices for Container Management](#best-practices-for-container-management)
      - [Common Docker Container Commands](#common-docker-container-commands)
      - [Summary](#summary-1)
  - [Docker Storage and Volumes](#docker-storage-and-volumes)
    - [Understanding Container Storage](#understanding-container-storage)
      - [Understanding How Docker Stores Container Data](#understanding-how-docker-stores-container-data)
      - [Understanding the Container Writable Layer](#understanding-the-container-writable-layer)
      - [Understanding the Copy-on-Write Mechanism](#understanding-the-copy-on-write-mechanism)
      - [Understanding Persistent and Temporary Storage](#understanding-persistent-and-temporary-storage)
      - [Understanding Bind Mounts and Volumes](#understanding-bind-mounts-and-volumes)
      - [Understanding tmpfs Mounts](#understanding-tmpfs-mounts)
      - [Understanding Storage Lifecycle](#understanding-storage-lifecycle)
      - [Understanding Storage Permissions](#understanding-storage-permissions)
    - [Working with Bind Mounts](#working-with-bind-mounts)
      - [What Is a Bind Mount?](#what-is-a-bind-mount)
      - [Understanding Bind Mount Syntax](#understanding-bind-mount-syntax)
      - [Creating a Bind Mount](#creating-a-bind-mount)
      - [Understanding Two-Way File Synchronization](#understanding-two-way-file-synchronization)
      - [Mounting a Single File](#mounting-a-single-file)
      - [Understanding Read-Only Bind Mounts](#understanding-read-only-bind-mounts)
      - [Understanding Bind Mount Propagation](#understanding-bind-mount-propagation)
      - [Handling Bind Mount Permissions](#handling-bind-mount-permissions)
      - [Understanding Bind Mount Limitations](#understanding-bind-mount-limitations)
      - [Cleaning Up Bind Mount Containers](#cleaning-up-bind-mount-containers)
    - [Managing Docker Volumes](#managing-docker-volumes-1)
      - [What Is a Docker Volume?](#what-is-a-docker-volume)
      - [Understanding Named Volumes](#understanding-named-volumes)
      - [Creating a Docker Volume](#creating-a-docker-volume)
      - [Listing Docker Volumes](#listing-docker-volumes)
      - [Inspecting Docker Volumes](#inspecting-docker-volumes)
      - [Mounting a Named Volume in a Container](#mounting-a-named-volume-in-a-container)
      - [Writing Data to a Docker Volume](#writing-data-to-a-docker-volume)
      - [Sharing a Volume Between Containers](#sharing-a-volume-between-containers)
      - [Understanding Anonymous Volumes](#understanding-anonymous-volumes)
      - [Understanding Volume Initialization](#understanding-volume-initialization)
      - [Using Volume Drivers](#using-volume-drivers)
      - [Removing Docker Volumes](#removing-docker-volumes)
      - [Removing Unused Volumes](#removing-unused-volumes)
      - [Backing Up Docker Volumes](#backing-up-docker-volumes)
      - [Restoring Docker Volumes from Backups](#restoring-docker-volumes-from-backups)
      - [Understanding Docker Volume Plugins](#understanding-docker-volume-plugins)
    - [Understanding Storage Drivers](#understanding-storage-drivers)
      - [What Is a Docker Storage Driver?](#what-is-a-docker-storage-driver)
      - [Understanding the Overlay Filesystem](#understanding-the-overlay-filesystem)
      - [Understanding overlay2](#understanding-overlay2)
      - [Understanding Other Storage Drivers](#understanding-other-storage-drivers)
      - [Understanding the VFS Storage Driver](#understanding-the-vfs-storage-driver)
      - [Understanding Storage Driver Selection](#understanding-storage-driver-selection)
      - [Understanding Storage Driver Performance](#understanding-storage-driver-performance)
      - [Understanding the Difference Between Storage Drivers and Volumes](#understanding-the-difference-between-storage-drivers-and-volumes)
      - [Understanding the Containerd Image Store and Snapshotters](#understanding-the-containerd-image-store-and-snapshotters)
      - [Understanding Docker Storage Locations](#understanding-docker-storage-locations)
      - [Changing Docker's Data Root](#changing-dockers-data-root)
      - [Understanding Storage Driver Limitations](#understanding-storage-driver-limitations)
      - [Best Practices for Docker Storage Management](#best-practices-for-docker-storage-management)
      - [Common Docker Storage Commands](#common-docker-storage-commands)
      - [Summary](#summary-2)
  - [Docker Networking](#docker-networking)
    - [Understanding Container Networking](#understanding-container-networking)
      - [Understanding Container Networking](#understanding-container-networking-1)
      - [Understanding Network Namespaces](#understanding-network-namespaces)
      - [Understanding Virtual Ethernet Interfaces](#understanding-virtual-ethernet-interfaces)
      - [Understanding Container IP Addresses](#understanding-container-ip-addresses)
      - [Understanding Container-to-Container Communication](#understanding-container-to-container-communication)
      - [Understanding Docker DNS](#understanding-docker-dns)
      - [Understanding Network Isolation](#understanding-network-isolation)
      - [Understanding Host and Container Networking](#understanding-host-and-container-networking)
    - [Working with Docker Network Drivers](#working-with-docker-network-drivers)
      - [Understanding Docker Network Drivers](#understanding-docker-network-drivers)
      - [Understanding the Bridge Network Driver](#understanding-the-bridge-network-driver)
      - [Understanding User-Defined Bridge Networks](#understanding-user-defined-bridge-networks)
      - [Understanding the Host Network Driver](#understanding-the-host-network-driver)
      - [Understanding the None Network Driver](#understanding-the-none-network-driver)
      - [Understanding the Overlay Network Driver](#understanding-the-overlay-network-driver)
      - [Understanding the Macvlan Network Driver](#understanding-the-macvlan-network-driver)
      - [Understanding the IPvlan Network Driver](#understanding-the-ipvlan-network-driver)
      - [Comparing Docker Network Drivers](#comparing-docker-network-drivers)
    - [Creating and Managing Docker Networks](#creating-and-managing-docker-networks)
      - [Listing Docker Networks](#listing-docker-networks)
      - [Creating a Docker Network](#creating-a-docker-network)
      - [Creating a Network with a Specific Driver](#creating-a-network-with-a-specific-driver)
      - [Configuring a Network Subnet](#configuring-a-network-subnet)
      - [Configuring Network Options](#configuring-network-options)
      - [Connecting a Container to a Network](#connecting-a-container-to-a-network)
      - [Connecting a Container to Multiple Networks](#connecting-a-container-to-multiple-networks)
      - [Disconnecting a Container from a Network](#disconnecting-a-container-from-a-network)
      - [Inspecting Docker Networks](#inspecting-docker-networks)
      - [Assigning a Static Container IP Address](#assigning-a-static-container-ip-address)
      - [Managing Network Aliases](#managing-network-aliases)
      - [Removing Docker Networks](#removing-docker-networks)
      - [Removing Unused Networks](#removing-unused-networks)
      - [Understanding Network Management Best Practices](#understanding-network-management-best-practices)
    - [Publishing Container Ports](#publishing-container-ports-1)
      - [Understanding Container Ports](#understanding-container-ports)
      - [Understanding Port Publishing Syntax](#understanding-port-publishing-syntax)
      - [Publishing Multiple Ports](#publishing-multiple-ports)
      - [Binding Published Ports to a Specific IP Address](#binding-published-ports-to-a-specific-ip-address)
      - [Publishing Ports on All Interfaces](#publishing-ports-on-all-interfaces)
      - [Understanding the Difference Between EXPOSE and -p](#understanding-the-difference-between-expose-and--p)
      - [Publishing a Range of Ports](#publishing-a-range-of-ports)
      - [Understanding Dynamic Host Port Assignment](#understanding-dynamic-host-port-assignment)
      - [Understanding Port Publishing and Firewall Rules](#understanding-port-publishing-and-firewall-rules)
      - [Checking Published Ports](#checking-published-ports)
      - [Understanding Port Conflicts](#understanding-port-conflicts)
      - [Understanding Internal Communication Without Published Ports](#understanding-internal-communication-without-published-ports)
      - [Understanding Port Publishing Best Practices](#understanding-port-publishing-best-practices)
    - [Inspecting Container Network Connectivity](#inspecting-container-network-connectivity)
      - [Inspecting Container Network Configuration](#inspecting-container-network-configuration)
      - [Inspecting Network Interfaces Inside Containers](#inspecting-network-interfaces-inside-containers)
      - [Testing Connectivity Between Containers](#testing-connectivity-between-containers)
      - [Testing Container-to-Host Connectivity](#testing-container-to-host-connectivity)
      - [Understanding Container DNS Troubleshooting](#understanding-container-dns-troubleshooting)
      - [Inspecting Container Network Membership](#inspecting-container-network-membership)
      - [Monitoring Container Network Statistics](#monitoring-container-network-statistics)
      - [Inspecting Network Traffic on the Docker Host](#inspecting-network-traffic-on-the-docker-host)
      - [Understanding Network Connectivity Problems](#understanding-network-connectivity-problems)
      - [Using a Diagnostic Container](#using-a-diagnostic-container)
      - [Troubleshooting a Docker Network Step by Step](#troubleshooting-a-docker-network-step-by-step)
      - [Docker Networking Best Practices](#docker-networking-best-practices)
      - [Common Docker Networking Commands](#common-docker-networking-commands)
      - [Summary](#summary-3)
  - [Container Runtime and Standards](#container-runtime-and-standards)
    - [Understanding Container Runtimes](#understanding-container-runtimes)
      - [Understanding Container Runtimes](#understanding-container-runtimes-1)
      - [Understanding High-Level and Low-Level Runtimes](#understanding-high-level-and-low-level-runtimes)
      - [Understanding the Linux Kernel's Role](#understanding-the-linux-kernels-role)
      - [Understanding Container Runtime Responsibilities](#understanding-container-runtime-responsibilities)
      - [Understanding Runtime and Container Images](#understanding-runtime-and-container-images)
      - [Understanding Runtime Interfaces](#understanding-runtime-interfaces)
    - [Understanding containerd and runc](#understanding-containerd-and-runc)
      - [Understanding containerd](#understanding-containerd)
      - [Understanding containerd Architecture](#understanding-containerd-architecture)
      - [Understanding the containerd Daemon](#understanding-the-containerd-daemon)
      - [Understanding containerd Namespaces](#understanding-containerd-namespaces)
      - [Understanding ctr](#understanding-ctr)
      - [Working with Images Using ctr](#working-with-images-using-ctr)
      - [Creating Containers with ctr](#creating-containers-with-ctr)
      - [Understanding containerd-shim](#understanding-containerd-shim)
      - [Understanding runc](#understanding-runc)
      - [Understanding runc and OCI Runtime Bundles](#understanding-runc-and-oci-runtime-bundles)
      - [Understanding runc Commands](#understanding-runc-commands)
      - [Understanding runc Lifecycle Operations](#understanding-runc-lifecycle-operations)
      - [Understanding the Difference Between containerd and runc](#understanding-the-difference-between-containerd-and-runc)
      - [Understanding Docker, containerd, and runc Together](#understanding-docker-containerd-and-runc-together)
    - [Understanding OCI Standards](#understanding-oci-standards)
      - [Understanding the Open Container Initiative](#understanding-the-open-container-initiative)
      - [Understanding the OCI Image Specification](#understanding-the-oci-image-specification)
      - [Understanding Image Manifests and Digests](#understanding-image-manifests-and-digests)
      - [Understanding the OCI Runtime Specification](#understanding-the-oci-runtime-specification)
      - [Understanding OCI Process Configuration](#understanding-oci-process-configuration)
      - [Understanding OCI Root Filesystem Configuration](#understanding-oci-root-filesystem-configuration)
      - [Understanding OCI Namespace Configuration](#understanding-oci-namespace-configuration)
      - [Understanding OCI Hooks](#understanding-oci-hooks)
      - [Understanding the OCI Distribution Specification](#understanding-the-oci-distribution-specification)
      - [Understanding the Container Runtime Interface (CRI)](#understanding-the-container-runtime-interface-cri)
      - [Understanding OCI and Container Interoperability](#understanding-oci-and-container-interoperability)
      - [Understanding OCI Standards Best Practices](#understanding-oci-standards-best-practices)
      - [Important OCI and Runtime References](#important-oci-and-runtime-references)
    - [Understanding the Container Runtime Lifecycle](#understanding-the-container-runtime-lifecycle)
      - [Understanding the Container Lifecycle](#understanding-the-container-lifecycle-2)
      - [Understanding Container Creation](#understanding-container-creation)
      - [Understanding Container Initialization](#understanding-container-initialization)
      - [Understanding Container Startup](#understanding-container-startup)
      - [Understanding the Container Main Process](#understanding-the-container-main-process)
      - [Understanding Container Process Management](#understanding-container-process-management)
      - [Understanding Container Signals](#understanding-container-signals)
      - [Understanding Container Stopping](#understanding-container-stopping)
      - [Understanding Container Restarting](#understanding-container-restarting)
      - [Understanding Container Pausing and Resuming](#understanding-container-pausing-and-resuming)
      - [Understanding Container Exit Status](#understanding-container-exit-status)
      - [Understanding Container Health Checks](#understanding-container-health-checks)
      - [Understanding Container Restart Policies](#understanding-container-restart-policies)
      - [Understanding Container Deletion](#understanding-container-deletion)
      - [Understanding Container Cleanup](#understanding-container-cleanup)
      - [Understanding the Complete Container Runtime Lifecycle](#understanding-the-complete-container-runtime-lifecycle)
      - [Troubleshooting Runtime Problems](#troubleshooting-runtime-problems)
      - [Container Runtime Best Practices](#container-runtime-best-practices)
      - [Summary](#summary-4)
  - [Linux Container Isolation Technologies](#linux-container-isolation-technologies)
    - [Understanding Linux Namespaces](#understanding-linux-namespaces)
      - [Understanding Linux Namespaces](#understanding-linux-namespaces-1)
      - [Understanding Linux Namespace Types](#understanding-linux-namespace-types)
      - [Understanding the PID Namespace](#understanding-the-pid-namespace)
      - [Understanding the Network Namespace](#understanding-the-network-namespace)
      - [Understanding the Mount Namespace](#understanding-the-mount-namespace)
      - [Understanding the UTS Namespace](#understanding-the-uts-namespace)
      - [Understanding the IPC Namespace](#understanding-the-ipc-namespace)
      - [Understanding the User Namespace](#understanding-the-user-namespace)
      - [Understanding the Cgroup Namespace](#understanding-the-cgroup-namespace)
      - [Understanding the Time Namespace](#understanding-the-time-namespace)
      - [Inspecting Linux Namespaces](#inspecting-linux-namespaces)
      - [Working with nsenter](#working-with-nsenter)
      - [Working with unshare](#working-with-unshare)
      - [Understanding Namespace Security Limitations](#understanding-namespace-security-limitations)
    - [Understanding Control Groups (cgroups)](#understanding-control-groups-cgroups)
      - [Understanding Control Groups](#understanding-control-groups)
      - [Understanding cgroups Architecture](#understanding-cgroups-architecture)
      - [Understanding cgroups v1](#understanding-cgroups-v1)
      - [Understanding cgroups v2](#understanding-cgroups-v2)
      - [Comparing cgroups v1 and v2](#comparing-cgroups-v1-and-v2)
      - [Understanding cgroup Filesystem](#understanding-cgroup-filesystem)
      - [Understanding CPU Limits](#understanding-cpu-limits)
      - [Understanding Memory Limits](#understanding-memory-limits)
      - [Understanding Process Limits with cgroups](#understanding-process-limits-with-cgroups)
      - [Understanding Block I/O Limits](#understanding-block-io-limits)
      - [Understanding CPU Sets](#understanding-cpu-sets)
      - [Inspecting Container cgroups](#inspecting-container-cgroups)
      - [Understanding systemd and cgroups](#understanding-systemd-and-cgroups)
      - [Understanding cgroups Best Practices](#understanding-cgroups-best-practices)
    - [Understanding Capabilities](#understanding-capabilities)
      - [Understanding Linux Capabilities](#understanding-linux-capabilities)
      - [Understanding Capability Sets](#understanding-capability-sets)
      - [Understanding Common Linux Capabilities](#understanding-common-linux-capabilities)
      - [Understanding Capability Names and Values](#understanding-capability-names-and-values)
      - [Understanding File Capabilities](#understanding-file-capabilities)
      - [Understanding Docker Container Capabilities](#understanding-docker-container-capabilities)
      - [Adding Capabilities to Containers](#adding-capabilities-to-containers)
      - [Dropping Capabilities](#dropping-capabilities)
      - [Understanding Privileged Containers](#understanding-privileged-containers)
      - [Understanding the Principle of Least Privilege](#understanding-the-principle-of-least-privilege)
    - [Understanding Seccomp and Security Profiles](#understanding-seccomp-and-security-profiles)
      - [Understanding Seccomp](#understanding-seccomp)
      - [Understanding Seccomp Modes](#understanding-seccomp-modes)
      - [Understanding Seccomp Actions](#understanding-seccomp-actions)
      - [Understanding Docker Seccomp Profiles](#understanding-docker-seccomp-profiles)
      - [Understanding Custom Seccomp Profiles](#understanding-custom-seccomp-profiles)
      - [Understanding AppArmor](#understanding-apparmor)
      - [Understanding AppArmor Modes](#understanding-apparmor-modes)
      - [Understanding SELinux](#understanding-selinux)
      - [Understanding SELinux Security Contexts](#understanding-selinux-security-contexts)
      - [Understanding SELinux and Containers](#understanding-selinux-and-containers)
      - [Comparing AppArmor and SELinux](#comparing-apparmor-and-selinux)
      - [Understanding Docker Security Profiles](#understanding-docker-security-profiles)
      - [Applying Container Security Best Practices](#applying-container-security-best-practices)
      - [Understanding Defense in Depth](#understanding-defense-in-depth)
      - [Summary](#summary-5)
  - [Resource Limits and Container Management](#resource-limits-and-container-management)
    - [Understanding Resource Limits](#understanding-resource-limits)
      - [Understanding Resource Limits](#understanding-resource-limits-1)
      - [Understanding Why Resource Limits Are Important](#understanding-why-resource-limits-are-important)
      - [Understanding cgroups and Resource Limits](#understanding-cgroups-and-resource-limits)
      - [Understanding Resource Reservations and Limits](#understanding-resource-reservations-and-limits)
      - [Understanding Hard and Soft Limits](#understanding-hard-and-soft-limits)
      - [Understanding Docker Resource Options](#understanding-docker-resource-options)
    - [Managing CPU Resources](#managing-cpu-resources)
      - [Understanding CPU Resource Management](#understanding-cpu-resource-management)
      - [Inspecting Available CPU Resources](#inspecting-available-cpu-resources)
      - [Limiting CPU Usage with --cpus](#limiting-cpu-usage-with---cpus)
      - [Understanding CPU Quota and Period](#understanding-cpu-quota-and-period)
      - [Managing CPU Shares](#managing-cpu-shares)
      - [Restricting Containers to Specific CPU Cores](#restricting-containers-to-specific-cpu-cores)
      - [Monitoring CPU Usage](#monitoring-cpu-usage)
      - [Updating CPU Limits of Running Containers](#updating-cpu-limits-of-running-containers)
    - [Managing Memory Resources](#managing-memory-resources)
      - [Understanding Memory Resource Management](#understanding-memory-resource-management)
      - [Inspecting Host Memory](#inspecting-host-memory)
      - [Setting Memory Limits](#setting-memory-limits)
      - [Understanding Memory Reservation](#understanding-memory-reservation)
      - [Understanding Memory and Swap Limits](#understanding-memory-and-swap-limits)
      - [Managing Memory Swappiness](#managing-memory-swappiness)
      - [Understanding the OOM Killer](#understanding-the-oom-killer)
      - [Understanding OOM Score and OOM Protection](#understanding-oom-score-and-oom-protection)
      - [Monitoring Memory Usage](#monitoring-memory-usage)
      - [Updating Memory Limits](#updating-memory-limits)
    - [Managing Process Limits with ulimits](#managing-process-limits-with-ulimits)
      - [Understanding ulimits](#understanding-ulimits)
      - [Understanding Soft and Hard Limits](#understanding-soft-and-hard-limits)
      - [Inspecting Common ulimit Values](#inspecting-common-ulimit-values)
      - [Setting ulimit Values](#setting-ulimit-values)
      - [Understanding Open File Descriptors](#understanding-open-file-descriptors)
      - [Understanding the nproc Limit](#understanding-the-nproc-limit)
      - [Understanding ulimits Inside Docker Containers](#understanding-ulimits-inside-docker-containers)
      - [Understanding Docker's Default ulimits](#understanding-dockers-default-ulimits)
      - [Configuring Persistent ulimits with PAM](#configuring-persistent-ulimits-with-pam)
      - [Managing Limits with systemd](#managing-limits-with-systemd)
    - [Inspecting Container Resource Usage](#inspecting-container-resource-usage)
      - [Understanding Container Resource Monitoring](#understanding-container-resource-monitoring)
      - [Monitoring Resources with docker stats](#monitoring-resources-with-docker-stats)
      - [Inspecting Container Configuration](#inspecting-container-configuration)
      - [Monitoring Processes Inside Containers](#monitoring-processes-inside-containers)
      - [Monitoring Resource Usage with cgroups](#monitoring-resource-usage-with-cgroups)
      - [Understanding Docker Resource Usage and Host Resource Usage](#understanding-docker-resource-usage-and-host-resource-usage)
      - [Creating a Resource Monitoring Script](#creating-a-resource-monitoring-script)
      - [Understanding Resource Monitoring Best Practices](#understanding-resource-monitoring-best-practices)
      - [Summary](#summary-6)
  - [Docker Compose](#docker-compose)
    - [Understanding Docker Compose](#understanding-docker-compose)
      - [What Is Docker Compose?](#what-is-docker-compose)
      - [Understanding Docker Compose Architecture](#understanding-docker-compose-architecture)
      - [Understanding Docker Compose Versions](#understanding-docker-compose-versions)
      - [Installing Docker Compose](#installing-docker-compose)
      - [Understanding Compose Projects](#understanding-compose-projects)
      - [Understanding the Compose File](#understanding-the-compose-file)
      - [Understanding Docker Compose Commands](#understanding-docker-compose-commands)
    - [Writing Compose Files](#writing-compose-files)
      - [Understanding YAML Syntax](#understanding-yaml-syntax)
      - [Defining Services](#defining-services)
      - [Specifying Container Images](#specifying-container-images)
      - [Building Images with Docker Compose](#building-images-with-docker-compose)
      - [Configuring Container Names](#configuring-container-names)
      - [Configuring Port Mapping](#configuring-port-mapping)
      - [Configuring Environment Variables](#configuring-environment-variables)
      - [Using Environment Files](#using-environment-files)
      - [Configuring Volumes](#configuring-volumes)
      - [Configuring Restart Policies](#configuring-restart-policies)
      - [Configuring Health Checks](#configuring-health-checks)
      - [Understanding Service Dependencies](#understanding-service-dependencies)
      - [Understanding Compose File Validation](#understanding-compose-file-validation)
    - [Managing Multi-Container Applications](#managing-multi-container-applications)
      - [Understanding Multi-Container Applications](#understanding-multi-container-applications)
      - [Building a Multi-Container Application](#building-a-multi-container-application)
      - [Starting a Compose Application](#starting-a-compose-application)
      - [Listing Compose Services](#listing-compose-services)
      - [Understanding Service Scaling](#understanding-service-scaling)
      - [Understanding Service Communication](#understanding-service-communication)
      - [Understanding Service Startup and Shutdown Order](#understanding-service-startup-and-shutdown-order)
      - [Understanding Profiles](#understanding-profiles)
      - [Understanding Multiple Compose Files](#understanding-multiple-compose-files)
      - [Understanding One-Off Containers](#understanding-one-off-containers)
    - [Managing Compose Services and Networks](#managing-compose-services-and-networks)
      - [Managing Compose Services](#managing-compose-services)
      - [Stopping and Removing Applications](#stopping-and-removing-applications)
      - [Executing Commands Inside Services](#executing-commands-inside-services)
      - [Viewing Service Logs](#viewing-service-logs)
      - [Rebuilding Services](#rebuilding-services)
      - [Understanding Compose Networks](#understanding-compose-networks)
      - [Creating Custom Networks](#creating-custom-networks)
      - [Understanding Network Isolation](#understanding-network-isolation-1)
      - [Configuring Network Drivers](#configuring-network-drivers)
      - [Configuring Network Subnets and Gateways](#configuring-network-subnets-and-gateways)
      - [Configuring External Networks](#configuring-external-networks)
      - [Inspecting Compose Networks](#inspecting-compose-networks)
      - [Understanding Network Aliases](#understanding-network-aliases)
      - [Managing Network Configuration Safely](#managing-network-configuration-safely)
      - [Troubleshooting Docker Compose Applications](#troubleshooting-docker-compose-applications)
      - [Understanding Docker Compose Best Practices](#understanding-docker-compose-best-practices)
      - [Summary](#summary-7)
  - [Container Security and Best Practices](#container-security-and-best-practices)
    - [Understanding Container Security Risks](#understanding-container-security-risks)
      - [Understanding the Container Security Model](#understanding-the-container-security-model)
      - [Understanding Container Escape](#understanding-container-escape)
      - [Understanding Privileged Container Risks](#understanding-privileged-container-risks)
      - [Understanding Excessive Container Permissions](#understanding-excessive-container-permissions)
      - [Understanding Insecure Container Images](#understanding-insecure-container-images)
      - [Understanding Sensitive Data Exposure](#understanding-sensitive-data-exposure)
      - [Understanding Container Network Security Risks](#understanding-container-network-security-risks)
      - [Understanding Resource Exhaustion Attacks](#understanding-resource-exhaustion-attacks)
      - [Understanding Supply Chain Security](#understanding-supply-chain-security)
    - [Managing Container Privileges](#managing-container-privileges)
      - [Understanding the Principle of Least Privilege](#understanding-the-principle-of-least-privilege-1)
      - [Running Containers as Non-Root Users](#running-containers-as-non-root-users)
      - [Understanding Linux Capabilities](#understanding-linux-capabilities-1)
      - [Dropping Unnecessary Capabilities](#dropping-unnecessary-capabilities)
      - [Managing Container Privileges with Docker](#managing-container-privileges-with-docker)
      - [Preventing Privilege Escalation](#preventing-privilege-escalation)
      - [Restricting Container Filesystem Access](#restricting-container-filesystem-access)
      - [Understanding User Namespace Remapping](#understanding-user-namespace-remapping)
    - [Securing Docker Images and Containers](#securing-docker-images-and-containers)
      - [Using Trusted Base Images](#using-trusted-base-images)
      - [Minimizing Container Images](#minimizing-container-images)
      - [Understanding Multi-Stage Builds](#understanding-multi-stage-builds-1)
      - [Using .dockerignore](#using-dockerignore)
      - [Avoiding Secrets in Docker Images](#avoiding-secrets-in-docker-images)
      - [Managing Docker Secrets](#managing-docker-secrets)
      - [Scanning Container Images for Vulnerabilities](#scanning-container-images-for-vulnerabilities)
      - [Verifying Image Integrity](#verifying-image-integrity)
      - [Using Read-Only Container Filesystems](#using-read-only-container-filesystems)
      - [Applying Seccomp Security Profiles](#applying-seccomp-security-profiles)
      - [Applying AppArmor and SELinux](#applying-apparmor-and-selinux)
      - [Securing Container Networks](#securing-container-networks)
      - [Protecting Docker Daemon Access](#protecting-docker-daemon-access)
      - [Monitoring Container Security](#monitoring-container-security)
    - [Applying Containerization Best Practices](#applying-containerization-best-practices)
      - [Following a Defense-in-Depth Strategy](#following-a-defense-in-depth-strategy)
      - [Keeping Images and Dependencies Updated](#keeping-images-and-dependencies-updated)
      - [Using Minimal and Reproducible Images](#using-minimal-and-reproducible-images)
      - [Applying Resource Restrictions](#applying-resource-restrictions)
      - [Managing Persistent Data Securely](#managing-persistent-data-securely)
      - [Managing Secrets Securely](#managing-secrets-securely)
      - [Securing Container Build Pipelines](#securing-container-build-pipelines)
      - [Applying a Container Security Checklist](#applying-a-container-security-checklist)
      - [Understanding Common Container Security Mistakes](#understanding-common-container-security-mistakes)
      - [Summary](#summary-8)
  - [Practical Exercises](#practical-exercises)
    - [Exercise 1: Understanding Containerization](#exercise-1-understanding-containerization)
    - [Exercise 2: Installing and Configuring Docker](#exercise-2-installing-and-configuring-docker)
    - [Exercise 3: Working with Docker Images](#exercise-3-working-with-docker-images)
    - [Exercise 4: Building a Custom Docker Image](#exercise-4-building-a-custom-docker-image)
    - [Exercise 5: Managing Docker Containers](#exercise-5-managing-docker-containers)
    - [Exercise 6: Understanding Container Storage](#exercise-6-understanding-container-storage)
    - [Exercise 7: Managing Docker Networks](#exercise-7-managing-docker-networks)
    - [Exercise 8: Understanding Container Runtimes](#exercise-8-understanding-container-runtimes)
    - [Exercise 9: Exploring Linux Namespaces](#exercise-9-exploring-linux-namespaces)
    - [Exercise 10: Understanding cgroups and Resource Control](#exercise-10-understanding-cgroups-and-resource-control)
    - [Exercise 11: Managing Linux Capabilities](#exercise-11-managing-linux-capabilities)
    - [Exercise 12: Managing Seccomp and Security Profiles](#exercise-12-managing-seccomp-and-security-profiles)
    - [Exercise 13: Managing Container Resource Limits and ulimits](#exercise-13-managing-container-resource-limits-and-ulimits)
    - [Exercise 14: Working with Docker Compose](#exercise-14-working-with-docker-compose)
    - [Exercise 15: Securing Docker Containers](#exercise-15-securing-docker-containers)
    - [Exercise 16: Scanning and Auditing Container Images](#exercise-16-scanning-and-auditing-container-images)
    - [Exercise 17: Building a Secure Multi-Container Application](#exercise-17-building-a-secure-multi-container-application)
    - [Exercise 18: Final Containerization Challenge](#exercise-18-final-containerization-challenge)
    - [Knowledge Check](#knowledge-check)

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

Docker Containers are isolated environments created from Docker Images. They provide a way to run applications and their dependencies in a consistent and portable environment.

Containers are one of the core components of Docker. Understanding how they are created, executed, monitored, and managed is essential for working with containerized applications.

In this section, we will explore the container lifecycle, learn how to create and run containers, inspect their status, manage their execution, execute commands inside them, analyze container logs, and remove containers when they are no longer needed.

### Understanding Container Lifecycle

#### What Is a Docker Container?

A Docker Container is an isolated instance of a Docker Image that runs an application or process.

A container uses the filesystem and configuration provided by its image, together with a writable layer that stores changes made during its lifetime.

Containers provide isolation between applications while sharing the host operating system's kernel.

Unlike traditional virtual machines, containers do not require a separate guest operating system kernel for each instance.

A Docker Container typically includes:

- An isolated filesystem.
- A running application or process.
- Environment variables.
- Network configuration.
- Resource constraints.
- Process and user settings.
- A writable container layer.
- Runtime configuration inherited from its image.

For example, an Nginx container can run a web server independently of other containers on the same Docker host.

Create an Nginx container:

```bash
docker run -d --name web-server nginx
```

In this example:

- Docker uses the `nginx` image.
- A new container named `web-server` is created.
- The Nginx process starts inside the container.
- The container runs in detached mode.

#### Understanding Containers and Images

Docker Images and Containers have different responsibilities.

An image is a read-only template, while a container is an instance created from that template.

When Docker creates a container, it combines the image's read-only layers with a writable container layer.

Conceptually:

```text
+----------------------------------+
|        Container Layer           |
|       (Read and Write)            |
+----------------------------------+
|          Image Layer 3            |
|            (Read Only)            |
+----------------------------------+
|          Image Layer 2            |
|            (Read Only)            |
+----------------------------------+
|          Image Layer 1            |
|            (Read Only)            |
+----------------------------------+
|          Base Image               |
|            (Read Only)            |
+----------------------------------+
```

Changes made inside a running container are generally stored in its writable layer.

For example:

```bash
docker run -it --name test-container ubuntu:24.04 bash
```

Inside the container:

```bash
touch /tmp/example.txt
echo "Hello Docker" > /tmp/example.txt
cat /tmp/example.txt
```

The file is stored in the container's writable layer.

Exit the container:

```bash
exit
```

Start it again:

```bash
docker start test-container
```

The file remains available because the container was stopped, not removed.

However, if you remove the container, its writable layer is removed as well.

For data that must survive container removal, use Docker Volumes or Bind Mounts.

#### Understanding Container States

Docker containers can exist in several lifecycle states.

Common states include:

| State | Description |
|---|---|
| `created` | The container has been created but has not started. |
| `running` | The container's main process is running. |
| `paused` | The container's processes are temporarily frozen. |
| `restarting` | Docker is restarting the container. |
| `exited` | The container's main process has terminated. |
| `dead` | The container is in a failed or unrecoverable state. |

You can inspect container states using:

```bash
docker ps -a
```

You can also retrieve the exact state of a container:

```bash
docker inspect --format '{{.State.Status}}' web-server
```

Check whether a container is running:

```bash
docker inspect --format '{{.State.Running}}' web-server
```

Check its exit code:

```bash
docker inspect --format '{{.State.ExitCode}}' web-server
```

Check its start time:

```bash
docker inspect --format '{{.State.StartedAt}}' web-server
```

Check its finish time:

```bash
docker inspect --format '{{.State.FinishedAt}}' web-server
```

These commands are useful when investigating containers that fail to start or terminate unexpectedly.

#### Understanding the Container Lifecycle

A typical Docker container lifecycle includes the following stages:

1. **Creation:** Docker creates a container using an image.
2. **Starting:** Docker starts the container's configured process.
3. **Running:** The main application process executes.
4. **Pausing:** The container's processes can temporarily be frozen.
5. **Stopping:** Docker sends a termination signal to the main process.
6. **Restarting:** Docker starts the stopped container again.
7. **Removal:** Docker removes the container and its writable layer.

A simplified lifecycle:

```text
        docker create
              |
              v
          Created
              |
        docker start
              |
              v
          Running
          /      \
         /        \
   docker pause   docker stop
       |              |
       v              v
     Paused         Exited
       |              |
  docker unpause      |
       |              |
       v              |
     Running <--------+
       |
  docker restart
       |
       v
     Running

     docker rm
         |
         v
      Removed
```

The actual Docker state model includes additional transitions and failure states, but this diagram illustrates the most common operations.

#### Understanding the Main Process

A container's lifecycle is strongly connected to its main process.

When the main process starts, the container enters the running state.

When the main process terminates, the container generally stops.

For example:

```bash
docker run ubuntu:24.04 echo "Hello Docker"
```

The `echo` command prints the message and exits.

Because the main process has finished, the container also exits.

Check the container:

```bash
docker ps -a
```

You should see the container with an `Exited` status.

Compare this with:

```bash
docker run -d --name web-server nginx
```

Nginx runs as the main process and remains active, so the container continues running.

**Important:** A container is not a virtual machine that automatically stays alive. Its lifecycle is normally determined by the process running as PID 1 inside the container.

#### Understanding PID 1 Inside Containers

The main process inside a Linux container normally runs as PID 1 within that container's PID namespace.

You can inspect the process:

```bash
docker exec web-server ps -ef
```

Or inspect its process information:

```bash
docker exec web-server sh -c 'cat /proc/1/status'
```

PID 1 has special responsibilities in Linux, including handling orphaned child processes.

Applications running directly as PID 1 should handle termination signals correctly and properly manage child processes.

Some applications do not handle signals or child processes correctly when running directly as PID 1.

A small init process, such as `tini`, can help with signal forwarding and child-process reaping.

Docker supports an init process through the `--init` option:

```bash
docker run -d --init --name my-app my-image
```

This is useful for applications that spawn child processes and do not manage them properly.

#### Understanding Container Isolation

Docker uses Linux kernel features to isolate containers.

Important mechanisms include:

**1. Namespaces**

Namespaces provide isolation for different system resources.

Common namespaces include:

- PID namespace: Isolates process IDs.
- Network namespace: Isolates network interfaces, routes, and network configuration.
- Mount namespace: Isolates filesystem mount points.
- UTS namespace: Isolates hostname and domain name information.
- IPC namespace: Isolates inter-process communication resources.
- User namespace: Provides user and group ID isolation.

**2. Control Groups (cgroups)**

Control groups manage and account for resource usage.

They can limit or monitor resources such as:

- CPU.
- Memory.
- Block I/O.
- Process counts.

**3. Linux Capabilities**

Capabilities divide traditional root privileges into smaller permission units.

Docker can remove unnecessary capabilities from a container to reduce its privileges.

**4. Security Mechanisms**

Docker can use security mechanisms such as:

- Seccomp.
- AppArmor.
- SELinux.
- Linux capabilities.
- User namespaces.

These mechanisms help restrict container access to host resources.

**Important:** Containers share the host kernel. They provide process and resource isolation, but they are not equivalent to a complete virtual machine security boundary.

### Creating and Running Containers

Docker provides several commands for creating and starting containers.

The most commonly used commands are:

- `docker run`
- `docker create`
- `docker start`

Understanding their differences is important for container management.

#### Understanding docker run

The `docker run` command creates and starts a new container from an image.

Syntax:

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

Example:

```bash
docker run nginx
```

This command:

1. Checks whether the Nginx image exists locally.
2. Downloads it if necessary.
3. Creates a container.
4. Starts the container.
5. Attaches the terminal to the container's standard output and error by default.

The command normally remains attached to the container's output until the container stops or the attachment is interrupted.

#### Running Containers in Detached Mode

Detached mode runs a container in the background.

Use the `-d` option:

```bash
docker run -d nginx
```

Example with a custom name:

```bash
docker run -d --name web-server nginx
```

The command returns the container ID.

List running containers:

```bash
docker ps
```

Detached mode is commonly used for long-running services such as:

- Web servers.
- Databases.
- Caches.
- Message brokers.
- Application backends.

#### Running Containers in Interactive Mode

Interactive mode allows you to interact with a process inside the container.

Use:

- `-i`: Keeps standard input open.
- `-t`: Allocates a pseudo-terminal.

Example:

```bash
docker run -it ubuntu:24.04 bash
```

You now have an interactive Bash shell inside the container.

Try:

```bash
whoami
hostname
pwd
ls /
```

Exit the container:

```bash
exit
```

When the shell is the container's main process, exiting it terminates that process and the container stops.

#### Running Containers with Custom Names

Docker automatically assigns a name if you do not specify one.

You can assign a custom name using `--name`:

```bash
docker run -d --name my-nginx nginx
```

Container names must be unique among existing containers.

If a container with the same name already exists, Docker returns an error.

Custom names make container management easier because you do not need to remember long container IDs.

For example:

```bash
docker stop my-nginx
docker start my-nginx
docker logs my-nginx
```

#### Running Containers with Port Mapping

Containers can run network services that need to be accessed from the host or other systems.

Docker uses the `-p` or `--publish` option to publish container ports.

Syntax:

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d \
    --name web-server \
    -p 8080:80 \
    nginx
```

In this example:

- `8080` is the host port.
- `80` is the container port.

Access the application:

```bash
curl http://localhost:8080
```

You can publish multiple ports:

```bash
docker run -d \
    --name web-app \
    -p 8080:80 \
    -p 8443:443 \
    nginx
```

You can also bind a published port to a specific host address:

```bash
docker run -d \
    --name local-web \
    -p 127.0.0.1:8080:80 \
    nginx
```

This makes the published port accessible through the host's loopback interface rather than all host interfaces.

To publish a UDP port:

```bash
docker run -d \
    --name dns-service \
    -p 5353:53/udp \
    dns-image
```

**Important:** Publishing a port without specifying a host IP generally binds it to all host interfaces. This may expose the service beyond the local machine, depending on host networking and firewall configuration.

Also, `EXPOSE` in a Dockerfile does not publish a port by itself.

#### Running Containers with Environment Variables

Environment variables are commonly used to configure containerized applications.

Use the `-e` or `--env` option:

```bash
docker run -d \
    --name app \
    -e APP_ENV=production \
    -e APP_PORT=8080 \
    my-app
```

You can pass variables from the host environment:

```bash
export APP_ENV=development

docker run -d \
    --name app \
    -e APP_ENV \
    my-app
```

You can also load variables from a file:

```bash
docker run -d \
    --name app \
    --env-file .env \
    my-app
```

Example `.env` file:

```text
APP_ENV=production
APP_PORT=8080
DEBUG=false
```

Environment variables are useful for separating application configuration from image construction.

**Security Note:** Environment variables are not a secure secret-management mechanism. Their values may be visible through container inspection or process environments. Avoid using them for highly sensitive credentials when a dedicated secrets mechanism is available.

#### Running Containers with Volume Mounts

Containers have writable layers, but data stored only in those layers is lost when the container is removed.

Docker supports volumes and bind mounts for persistent storage.

Example using a named volume:

```bash
docker volume create web-data
```

Run a container with the volume:

```bash
docker run -d \
    --name web-server \
    -v web-data:/usr/share/nginx/html \
    nginx
```

The volume stores data independently of the container's writable layer.

Example using a bind mount:

```bash
docker run -d \
    --name web-server \
    --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html \
    nginx
```

The `html` directory on the host is mounted into the container.

**Important:** Mounting a volume over a directory in the container hides the files that were previously visible at that location. Plan mount points carefully.

#### Running Containers with Resource Limits

Docker allows administrators to limit container resource consumption.

For example, limit memory:

```bash
docker run -d \
    --name limited-app \
    --memory=512m \
    nginx
```

Limit CPU usage:

```bash
docker run -d \
    --name cpu-limited-app \
    --cpus=1.5 \
    nginx
```

Limit the number of processes:

```bash
docker run -d \
    --name process-limited-app \
    --pids-limit=100 \
    nginx
```

Set a memory reservation:

```bash
docker run -d \
    --name reserved-app \
    --memory=512m \
    --memory-reservation=256m \
    nginx
```

Resource limits are important when multiple containers share the same host.

The actual behavior depends on kernel and cgroup support.

#### Understanding docker create

The `docker create` command creates a container without starting it.

Syntax:

```bash
docker create [OPTIONS] IMAGE
```

Example:

```bash
docker create --name my-container nginx
```

The container is created but remains in the `created` state.

Check its status:

```bash
docker ps -a
```

Start it later:

```bash
docker start my-container
```

This separation is useful when you want to configure or prepare a container before starting it.

#### Running Containers with Restart Policies

Docker supports restart policies that determine whether containers should restart after stopping.

Common policies include:

| Policy | Description |
|---|---|
| `no` | Do not automatically restart the container. |
| `on-failure` | Restart when the container exits with a non-zero status. |
| `always` | Always restart the container after it stops, subject to Docker daemon behavior. |
| `unless-stopped` | Restart unless the container was explicitly stopped by the user or Docker API. |

Example:

```bash
docker run -d \
    --name web-server \
    --restart unless-stopped \
    nginx
```

Another example:

```bash
docker run -d \
    --name app \
    --restart on-failure:5 \
    my-app
```

This allows up to five restart attempts following failures.

You can inspect the configured restart policy:

```bash
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' web-server
```

Update the restart policy of an existing container:

```bash
docker update --restart unless-stopped web-server
```

**Important:** Restart policies are not health checks. A container can remain running even if its application is unhealthy. Restart policies also do not replace application-level recovery and monitoring.

#### Running Containers with a Specific User

By default, a container runs using the user configured by its image.

You can override the user using `--user`:

```bash
docker run -d \
    --name app \
    --user 1000:1000 \
    my-app
```

You can also use a username when it exists inside the image:

```bash
docker run -it --user appuser my-app sh
```

Running containers with non-root users reduces the impact of certain security vulnerabilities.

Ensure that the selected user has permission to access the required files and directories.

#### Running Containers with a Read-Only Filesystem

Docker supports read-only container root filesystems.

Example:

```bash
docker run -d \
    --name secure-web \
    --read-only \
    nginx
```

The container cannot modify its root filesystem.

Some applications need writable temporary directories. You can provide a temporary filesystem:

```bash
docker run -d \
    --name secure-app \
    --read-only \
    --tmpfs /tmp \
    my-app
```

This approach can reduce the risk of unwanted filesystem modifications.

However, applications that need writable configuration, cache, or data directories must be configured with appropriate mounts.

### Listing and Inspecting Containers

Docker provides commands for listing containers and examining their configuration, state, processes, and resource usage.

These commands are essential for monitoring and troubleshooting.

#### Listing Running Containers

Use `docker ps` to list running containers:

```bash
docker ps
```

Example output:

```text
CONTAINER ID   IMAGE   COMMAND                  CREATED        STATUS        PORTS                  NAMES
a1b2c3d4e5f6   nginx   "/docker-entrypoint..."  5 minutes ago  Up 5 minutes  0.0.0.0:8080->80/tcp   web-server
```

The output includes:

- **CONTAINER ID:** Unique container identifier.
- **IMAGE:** Image used to create the container.
- **COMMAND:** Main command executed by the container.
- **CREATED:** Container creation time.
- **STATUS:** Current container status.
- **PORTS:** Published ports and network mappings.
- **NAMES:** Container name.

#### Listing All Containers

By default, `docker ps` displays only running containers.

To display all containers, including stopped ones:

```bash
docker ps -a
```

Equivalent command:

```bash
docker container ls -a
```

You can list only container IDs:

```bash
docker ps -q
```

List all container IDs:

```bash
docker ps -aq
```

These options are useful in shell scripts and automation.

#### Filtering Containers

Docker supports filters to narrow down container listings.

List containers by name:

```bash
docker ps -a --filter "name=web-server"
```

List containers by status:

```bash
docker ps -a --filter "status=exited"
```

List running containers:

```bash
docker ps --filter "status=running"
```

List containers created from a specific image:

```bash
docker ps -a --filter "ancestor=nginx"
```

List containers that exited with a specific exit code:

```bash
docker ps -a --filter "exited=1"
```

List containers created after another container:

```bash
docker ps -a --filter "since=web-server"
```

Filters are particularly useful when managing many containers.

#### Displaying Container IDs and Names

Display only container IDs:

```bash
docker ps -q
```

Display container names:

```bash
docker ps --format '{{.Names}}'
```

Display IDs, names, images, and status:

```bash
docker ps -a --format 'table {{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Status}}'
```

Format output as JSON:

```bash
docker ps --format '{{json .}}'
```

Formatted output is useful for automation and reporting.

#### Inspecting Container Details

The `docker inspect` command provides detailed information about a container.

Syntax:

```bash
docker inspect CONTAINER
```

Example:

```bash
docker inspect web-server
```

The output contains detailed JSON metadata, including:

- Container ID.
- Image ID.
- Creation timestamp.
- Container state.
- Process configuration.
- Environment variables.
- Network settings.
- Mounted volumes.
- Port bindings.
- Restart policy.
- Resource configuration.
- Security options.

Inspect multiple containers:

```bash
docker inspect web-server database
```

Display only the container's IP address:

```bash
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-server
```

Display the container's hostname:

```bash
docker inspect --format '{{.Config.Hostname}}' web-server
```

Display the container's image:

```bash
docker inspect --format '{{.Config.Image}}' web-server
```

Display its configured command:

```bash
docker inspect --format '{{json .Config.Cmd}}' web-server
```

Display its environment variables:

```bash
docker inspect --format '{{json .Config.Env}}' web-server
```

Display its restart policy:

```bash
docker inspect --format '{{json .HostConfig.RestartPolicy}}' web-server
```

Display its mount information:

```bash
docker inspect --format '{{json .Mounts}}' web-server
```

These commands are useful when troubleshooting configuration and networking problems.

**Security Note:** Container inspection can reveal environment variables and other configuration details. Protect access to the Docker daemon and its API.

#### Checking Container Processes

Use `docker top` to display processes running inside a container.

Syntax:

```bash
docker top CONTAINER
```

Example:

```bash
docker top web-server
```

You can also specify process options:

```bash
docker top web-server -ef
```

This is useful for understanding which processes are running inside a container.

Another option is to execute process-listing commands inside the container:

```bash
docker exec web-server ps aux
```

The second approach requires the relevant process-listing utility to exist in the image.

#### Monitoring Container Resource Usage

Use `docker stats` to monitor resource consumption.

Display statistics for running containers:

```bash
docker stats
```

Example output:

```text
CONTAINER ID   NAME         CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O
a1b2c3d4e5f6   web-server   0.20%   30MiB / 2GiB        1.46%   1.2kB / 0B    0B / 8kB
```

The output provides information such as:

- CPU usage.
- Memory consumption.
- Memory limits.
- Network input and output.
- Block device input and output.
- Process count.

Monitor a specific container:

```bash
docker stats web-server
```

Display a single snapshot instead of continuous updates:

```bash
docker stats --no-stream
```

Monitor multiple containers:

```bash
docker stats web-server database
```

Resource monitoring helps identify:

- High CPU consumption.
- Memory pressure.
- Unexpected network traffic.
- Excessive disk I/O.
- Resource-intensive applications.

**Important:** Docker's displayed resource metrics are not identical to application-level performance measurements. Interpret them together with host and application monitoring.

#### Inspecting Container Changes

The `docker diff` command displays filesystem changes made inside a container compared with its image.

Syntax:

```bash
docker diff CONTAINER
```

Example:

```bash
docker diff web-server
```

The output uses the following markers:

| Marker | Meaning |
|---|---|
| `A` | A file or directory was added. |
| `C` | A file or directory was changed. |
| `D` | A file or directory was deleted. |

For example:

```text
A /tmp/example.txt
C /etc
D /etc/old-config.conf
```

This is useful when investigating unexpected filesystem changes.

The command primarily reports changes in the container's writable layer. It does not provide a complete audit of all runtime activity or changes made through mounted volumes.

### Starting, Stopping, and Restarting Containers

Docker provides commands to control the execution state of containers.

These commands are essential for application maintenance, troubleshooting, and deployment operations.

#### Starting a Container

Use `docker start` to start an existing stopped container.

Syntax:

```bash
docker start CONTAINER
```

Example:

```bash
docker start web-server
```

Start multiple containers:

```bash
docker start web-server database
```

Start a container and attach the terminal to its standard input and output:

```bash
docker start -ai my-container
```

The `-a` option attaches output, while `-i` keeps standard input open.

Starting a container does not create a new container. It reuses the existing container and its writable layer.

#### Stopping a Container

Use `docker stop` to gracefully stop a running container.

Syntax:

```bash
docker stop [OPTIONS] CONTAINER
```

Example:

```bash
docker stop web-server
```

Docker normally sends `SIGTERM` to the container's main process.

If the process does not stop within the configured timeout, Docker sends `SIGKILL`.

Specify a custom timeout:

```bash
docker stop --time 30 web-server
```

This allows up to 30 seconds for graceful termination before Docker forcefully terminates the process.

Stop multiple containers:

```bash
docker stop web-server database cache
```

You can also stop all running containers:

```bash
docker stop $(docker ps -q)
```

If there are no running containers, the command substitution may produce an empty argument list. For scripts, handle this case explicitly.

For example:

```bash
containers=$(docker ps -q)

if [ -n "$containers" ]; then
    docker stop $containers
fi
```

This simple example assumes the container IDs returned by Docker and should be handled carefully in more complex scripts.

#### Understanding Graceful Shutdown

Graceful shutdown allows an application to finish ongoing work before terminating.

When Docker stops a container, it sends a termination signal to its main process.

Applications should use this opportunity to:

- Stop accepting new requests.
- Complete or safely cancel ongoing operations.
- Close database connections.
- Flush buffered data.
- Release resources.
- Save required state.
- Terminate child processes.

For example, a web application should stop accepting new requests and allow active requests to finish when possible.

The application must handle the termination signal correctly.

If the application ignores the signal or takes longer than the configured timeout, Docker eventually sends `SIGKILL`.

`SIGKILL` cannot be caught or handled by the application.

#### Killing a Container

The `docker kill` command sends a signal to the main process of a container.

Syntax:

```bash
docker kill CONTAINER
```

Example:

```bash
docker kill web-server
```

By default, Docker sends `SIGKILL`.

You can specify another signal:

```bash
docker kill --signal SIGTERM web-server
```

Another example:

```bash
docker kill --signal SIGHUP web-server
```

Unlike `docker stop`, `docker kill` does not provide the same graceful timeout-and-escalation sequence.

Use it when immediate termination is necessary or when a process is not responding to normal shutdown.

#### Restarting a Container

Use `docker restart` to stop and start an existing container.

Syntax:

```bash
docker restart CONTAINER
```

Example:

```bash
docker restart web-server
```

Restart multiple containers:

```bash
docker restart web-server database
```

Specify a timeout:

```bash
docker restart --time 20 web-server
```

Docker attempts to stop the container gracefully before starting it again.

Restarting a container does not create a new container. Its writable layer and configuration are preserved.

However, restarting a container does not necessarily fix the underlying cause of an application failure.

Investigate logs and application health before using repeated restarts as a troubleshooting strategy.

#### Pausing and Unpausing Containers

Docker can temporarily freeze processes inside a container.

Pause a container:

```bash
docker pause web-server
```

Resume it:

```bash
docker unpause web-server
```

Pause multiple containers:

```bash
docker pause web-server database
```

Check the container state:

```bash
docker inspect --format '{{.State.Status}}' web-server
```

A paused container remains present, but its processes are suspended.

This can be useful for temporary inspection or administrative operations.

However, pausing a container is not the same as stopping it. The container's processes do not perform a graceful shutdown.

#### Understanding Container Exit Codes

When a container stops, Docker records the exit status of its main process.

Check the exit code:

```bash
docker inspect --format '{{.State.ExitCode}}' web-server
```

Common exit codes include:

| Exit Code | Meaning |
|---|---|
| `0` | The process completed successfully. |
| `1` | A general application error. |
| `2` | Commonly indicates incorrect usage or invalid arguments, depending on the application. |
| `126` | A command was found but could not be executed. |
| `127` | A command was not found. |
| `137` | Commonly associated with termination by `SIGKILL`. |
| `143` | Commonly associated with termination by `SIGTERM`. |

These values provide useful clues, but they do not always reveal the exact reason for a failure.

For example, exit code `137` can result from an OOM kill or another source of `SIGKILL`.

Inspect additional state information:

```bash
docker inspect --format '{{json .State}}' web-server
```

Look for:

- `ExitCode`
- `Error`
- `OOMKilled`
- `StartedAt`
- `FinishedAt`

### Executing Commands Inside Containers

Docker allows administrators to execute commands inside running containers without creating a new container.

This is useful for debugging, inspecting configuration, testing connectivity, and performing administrative operations.

The primary command for this purpose is `docker exec`.

#### Understanding docker exec

The `docker exec` command executes a new process inside an existing running container.

Syntax:

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

Example:

```bash
docker exec web-server ls /
```

This command executes `ls /` inside the `web-server` container.

You can execute commands without opening an interactive shell:

```bash
docker exec web-server hostname
docker exec web-server whoami
docker exec web-server pwd
```

The container must be running when `docker exec` is used.

It does not work with stopped containers.

#### Opening an Interactive Shell

One of the most common uses of `docker exec` is opening a shell inside a running container.

Example:

```bash
docker exec -it web-server bash
```

If Bash is not installed, use `sh`:

```bash
docker exec -it web-server sh
```

The `-i` option keeps standard input open.

The `-t` option allocates a pseudo-terminal.

Inside the container, you can execute commands such as:

```bash
whoami
hostname
pwd
ls -la
cat /etc/os-release
```

Exit the shell:

```bash
exit
```

Exiting the interactive shell does not normally stop the container because the shell started by `docker exec` is a separate process from the container's main process.

#### Executing Commands as a Different User

Docker allows you to specify which user should execute a command.

Use `--user` or `-u`:

```bash
docker exec -u root web-server whoami
```

Execute a command using a specific UID:

```bash
docker exec -u 1000 web-server id
```

Specify both UID and GID:

```bash
docker exec -u 1000:1000 web-server id
```

This is useful when:

- Inspecting files with different permissions.
- Troubleshooting permission problems.
- Running administrative commands.
- Testing application access restrictions.

Use elevated privileges only when necessary.

#### Setting Environment Variables for Executed Commands

You can define environment variables for a process started with `docker exec`.

Example:

```bash
docker exec \
    -e APP_ENV=debug \
    web-server \
    printenv APP_ENV
```

The variable is available to the process started by this `docker exec` command.

It does not permanently modify the container's original environment configuration.

#### Setting a Working Directory

Use `--workdir` or `-w` to specify the working directory for the executed command.

Example:

```bash
docker exec -w /var/log web-server pwd
```

Another example:

```bash
docker exec -w /tmp web-server ls -la
```

This is useful when working with applications that store files in specific directories.

#### Running Background Commands

You can execute a command without attaching to its output.

For example:

```bash
docker exec -d web-server touch /tmp/test-file
```

The `-d` option runs the command in detached mode.

Verify the file:

```bash
docker exec web-server ls -l /tmp/test-file
```

This can be useful for short administrative tasks.

However, avoid using `docker exec` as a replacement for a proper service-management or application orchestration mechanism.

#### Inspecting Processes Inside a Container

Execute process-listing commands:

```bash
docker exec web-server ps aux
```

Display process IDs:

```bash
docker exec web-server ps -ef
```

Inspect PID 1:

```bash
docker exec web-server sh -c 'cat /proc/1/cmdline'
```

The availability of commands such as `ps`, `bash`, and `top` depends on the image.

Minimal images may not include common troubleshooting utilities.

For example, Alpine-based images commonly use BusyBox utilities and may not include Bash.

#### Understanding docker exec vs. docker attach

Both commands allow interaction with a running container, but they work differently.

| Command | Description |
|---|---|
| `docker exec` | Starts a new process inside a running container. |
| `docker attach` | Attaches to the existing main process's standard input and output streams. |

Example using `exec`:

```bash
docker exec -it web-server sh
```

This starts a new shell process.

Example using `attach`:

```bash
docker attach web-server
```

This connects to the container's main process streams.

**Important:** Detaching from an attached container without stopping it can be done using the default key sequence `Ctrl+P`, followed by `Ctrl+Q`, when supported by the client configuration.

Pressing `Ctrl+C` may send an interrupt signal to the attached process and can stop the container if that process is its main process.

For most administrative tasks, `docker exec -it` is safer and more convenient.

### Viewing Container Logs

Container logs provide information about application activity, errors, warnings, and runtime behavior.

Docker captures the standard output and standard error streams of the container's main process through its configured logging mechanism.

The primary command for viewing these logs is `docker logs`.

#### Understanding Container Logging

Linux processes commonly use three standard streams:

| Stream | Description |
|---|---|
| `stdin` | Standard input, usually file descriptor `0`. |
| `stdout` | Standard output, usually file descriptor `1`. |
| `stderr` | Standard error, usually file descriptor `2`. |

Docker's logging system can collect the output written to standard output and standard error.

Applications should generally write operational logs to these streams when running inside containers.

For example, an application can write normal messages to standard output and errors to standard error.

Docker can then collect these messages through its logging driver.

**Important:** Docker does not automatically capture every application log file. If an application writes logs only to an internal file, those messages may not appear in `docker logs`.

#### Displaying Container Logs

Use `docker logs` to display a container's logs.

Syntax:

```bash
docker logs CONTAINER
```

Example:

```bash
docker logs web-server
```

Display logs from another container:

```bash
docker logs database
```

You can inspect logs from running or stopped containers, as long as the relevant log data remains available through the logging system.

#### Following Logs in Real Time

Use `-f` or `--follow` to continuously display new log messages.

Example:

```bash
docker logs -f web-server
```

This is similar to using:

```bash
tail -f
```

Press `Ctrl+C` to stop following the logs.

Following logs is useful when:

- Starting a new application.
- Troubleshooting startup failures.
- Monitoring incoming requests.
- Investigating application errors.
- Testing configuration changes.

Stopping the log-following command does not normally stop the container.

#### Displaying Recent Log Entries

Use `--tail` to display only the most recent log lines.

Example:

```bash
docker logs --tail 50 web-server
```

This displays the last 50 log entries.

Display the last 100 lines:

```bash
docker logs --tail 100 web-server
```

Display all available log entries:

```bash
docker logs --tail all web-server
```

This is useful when containers generate large amounts of log output.

#### Displaying Logs with Timestamps

Use `-t` or `--timestamps` to include timestamps.

Example:

```bash
docker logs -t web-server
```

Follow logs with timestamps:

```bash
docker logs -f -t web-server
```

Timestamps are useful for correlating application events with:

- System logs.
- Network events.
- Database activity.
- Monitoring alerts.
- Other container logs.

#### Filtering Logs by Time

Docker supports time-based log filtering.

Display logs generated since a specific duration:

```bash
docker logs --since 30m web-server
```

Display logs from the last hour:

```bash
docker logs --since 1h web-server
```

Display logs since a specific timestamp:

```bash
docker logs --since "2026-12-01T10:00:00" web-server
```

Display logs before a specific timestamp:

```bash
docker logs --until "2026-12-01T12:00:00" web-server
```

Combine time filtering with a line limit:

```bash
docker logs --since 1h --tail 100 web-server
```

The time values are interpreted according to Docker's supported timestamp and duration formats.

#### Searching Container Logs

You can combine Docker logs with standard Linux text-processing commands.

Search for errors:

```bash
docker logs web-server 2>&1 | grep -i error
```

Search for warnings:

```bash
docker logs web-server 2>&1 | grep -i warning
```

Count error messages:

```bash
docker logs web-server 2>&1 | grep -ic error
```

Display the last 20 lines containing errors:

```bash
docker logs web-server 2>&1 | grep -i error | tail -n 20
```

Search for a specific IP address:

```bash
docker logs web-server 2>&1 | grep "192.0.2.10"
```

The `2>&1` redirection combines standard error and standard output for the pipeline.

#### Understanding Docker Logging Drivers

Docker uses logging drivers to collect and manage container logs.

Common logging drivers include:

| Driver | Description |
|---|---|
| `json-file` | Stores container logs as JSON files. |
| `local` | Stores logs using Docker's optimized local format. |
| `journald` | Sends logs to systemd journal. |
| `syslog` | Sends logs to a syslog server. |
| `fluentd` | Sends logs to Fluentd. |
| `gelf` | Sends logs using the Graylog Extended Log Format. |
| `awslogs` | Sends logs to Amazon CloudWatch Logs. |
| `splunk` | Sends logs to Splunk. |
| `none` | Disables Docker logging for the container. |

Check the default logging driver:

```bash
docker info --format '{{.LoggingDriver}}'
```

Inspect a container's logging configuration:

```bash
docker inspect --format '{{json .HostConfig.LogConfig}}' web-server
```

You can configure the default logging driver in Docker's daemon configuration.

A common configuration file is:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "log-driver": "local"
}
```

After changing daemon-level configuration, Docker may need to be restarted.

**Important:** Changing the default logging driver generally affects newly created containers. Existing containers retain their own logging configuration.

#### Configuring Log Rotation

Container logs can consume large amounts of disk space.

The `json-file` and `local` logging drivers support log rotation configuration.

Example Docker daemon configuration:

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

This configures the local logging driver to rotate log files based on the configured size and file count.

Another example using `json-file`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

The logging options are strings in the daemon configuration.

You can also configure logging options for an individual container:

```bash
docker run -d \
    --name web-server \
    --log-driver local \
    --log-opt max-size=10m \
    --log-opt max-file=3 \
    nginx
```

**Important:** Logging configuration should be planned before deploying containers in production. Uncontrolled logs can consume significant disk space and affect host availability.

#### Understanding Limitations of docker logs

The `docker logs` command depends on the container's logging configuration and logging driver.

Some remote logging configurations may not provide the same local log retrieval behavior as the default local drivers.

Also, applications that write logs only to files inside their containers may not appear in Docker's log output.

For reliable logging:

- Prefer application logs written to standard output and standard error.
- Configure appropriate logging drivers.
- Implement log rotation or centralized log collection.
- Include timestamps and useful context.
- Avoid logging passwords, tokens, and sensitive personal information.

### Removing Containers

Docker containers can be removed when they are no longer needed.

Removing unnecessary containers helps maintain an organized environment and frees storage resources.

However, container removal can permanently delete data stored in the container's writable layer.

#### Removing a Stopped Container

Use `docker rm` to remove a stopped container.

Syntax:

```bash
docker rm CONTAINER
```

Example:

```bash
docker rm web-server
```

Remove multiple containers:

```bash
docker rm web-server database cache
```

List containers before removing them:

```bash
docker ps -a
```

Docker normally refuses to remove a running container.

Stop it first:

```bash
docker stop web-server
docker rm web-server
```

You can also use:

```bash
docker container rm web-server
```

This is the longer form of the same command.

#### Removing a Running Container

Docker provides the `-f` or `--force` option to forcefully remove a running container.

Example:

```bash
docker rm -f web-server
```

Docker stops the container and removes it.

This operation can interrupt application activity and may cause unfinished operations to fail.

Prefer graceful shutdown and normal removal when possible.

#### Removing Containers Automatically

Use the `--rm` option when creating a container to automatically remove it after its main process exits.

Example:

```bash
docker run --rm ubuntu:24.04 echo "Temporary Container"
```

The container is created, executes the command, and is automatically removed after the process finishes.

This is useful for:

- Temporary testing.
- One-time commands.
- Build utilities.
- Short-lived diagnostic tasks.
- Simple automation jobs.

**Important:** The `--rm` option removes the container after it exits. Do not use it when you need to preserve the container for later inspection or when you expect to restart it.

#### Removing All Stopped Containers

Use:

```bash
docker container prune
```

Docker asks for confirmation before removing all stopped containers.

Skip confirmation:

```bash
docker container prune -f
```

You can also remove stopped containers that meet a filter condition.

For example, remove stopped containers created more than 24 hours ago:

```bash
docker container prune --filter "until=24h"
```

This is useful for routine cleanup on development systems.

#### Removing All Containers

To remove every container, including running containers, first stop them:

```bash
docker stop $(docker ps -q)
```

Then remove all containers:

```bash
docker rm $(docker ps -aq)
```

A safer script should handle empty container lists:

```bash
containers=$(docker ps -aq)

if [ -n "$containers" ]; then
    docker rm -f $containers
else
    echo "No containers found."
fi
```

**Warning:** These commands can remove important application containers. Never run them blindly on production hosts.

#### Removing Containers with Volumes

Docker containers can use anonymous volumes and named volumes.

By default, removing a container does not remove its associated named volumes.

To remove anonymous volumes associated with a container, use:

```bash
docker rm -v web-server
```

The `-v` option removes anonymous volumes associated with the container.

It does not automatically remove named volumes.

To remove a named volume explicitly:

```bash
docker volume rm web-data
```

Before removing a volume, inspect its contents and verify that the data is no longer needed.

**Important:** Volumes may contain databases, application files, backups, and other persistent data. Removing a volume can permanently destroy that data.

#### Understanding Container Removal and Data Persistence

It is important to distinguish between the container writable layer and persistent storage.

| Storage Type | Behavior After Container Removal |
|---|---|
| Container writable layer | Removed with the container. |
| Named volume | Normally remains available. |
| Bind mount | Host files remain unless separately deleted. |
| Anonymous volume | Usually remains unless explicitly removed or managed by another cleanup operation. |

For example, create a named volume:

```bash
docker volume create app-data
```

Create a container using that volume:

```bash
docker run -d \
    --name app \
    -v app-data:/data \
    nginx
```

Remove the container:

```bash
docker rm -f app
```

The named volume still exists:

```bash
docker volume ls
```

The volume can be reused by another container.

This separation is important when managing stateful applications such as databases.

#### Understanding Container Cleanup Commands

Docker provides several cleanup commands.

| Command | Description |
|---|---|
| `docker container prune` | Removes all stopped containers. |
| `docker rm CONTAINER` | Removes a specific stopped container. |
| `docker rm -f CONTAINER` | Forcefully removes a container. |
| `docker rm -v CONTAINER` | Also removes associated anonymous volumes. |
| `docker system prune` | Removes several categories of unused Docker resources. |
| `docker system df` | Displays Docker disk usage. |

Before cleaning up Docker resources, inspect the current environment:

```bash
docker ps -a
docker image ls
docker volume ls
docker network ls
docker system df
```

This helps prevent accidental deletion of important resources.

#### Best Practices for Container Management

Follow these practices when managing Docker containers:

1. Give containers meaningful names.
2. Use explicit image versions for predictable deployments.
3. Use restart policies for services that require automatic recovery.
4. Configure resource limits where appropriate.
5. Monitor container status and resource consumption.
6. Use `docker inspect` when troubleshooting configuration issues.
7. Review container logs regularly.
8. Prefer graceful shutdown over forced termination.
9. Use non-root users whenever possible.
10. Store persistent data in volumes or bind mounts.
11. Avoid storing important data only in the container writable layer.
12. Use `--rm` for temporary containers when appropriate.
13. Remove unused containers after reviewing their purpose.
14. Protect access to the Docker daemon.
15. Avoid broad cleanup commands on production systems without reviewing their impact.

#### Common Docker Container Commands

| Command | Description |
|---|---|
| `docker run IMAGE` | Create and start a container. |
| `docker create IMAGE` | Create a container without starting it. |
| `docker start CONTAINER` | Start a stopped container. |
| `docker stop CONTAINER` | Gracefully stop a container. |
| `docker restart CONTAINER` | Restart a container. |
| `docker kill CONTAINER` | Send a signal to the main process. |
| `docker pause CONTAINER` | Pause container processes. |
| `docker unpause CONTAINER` | Resume paused processes. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker inspect CONTAINER` | Display container metadata. |
| `docker top CONTAINER` | Display container processes. |
| `docker stats` | Monitor resource usage. |
| `docker diff CONTAINER` | Display filesystem changes. |
| `docker exec CONTAINER COMMAND` | Execute a command inside a running container. |
| `docker logs CONTAINER` | Display container logs. |
| `docker attach CONTAINER` | Attach to a container's main process streams. |
| `docker rm CONTAINER` | Remove a stopped container. |
| `docker rm -f CONTAINER` | Forcefully remove a container. |
| `docker container prune` | Remove stopped containers. |

#### Summary

Docker Containers are isolated runtime environments created from Docker Images. Their lifecycle is controlled by the main process running inside them, and Docker provides commands for creating, starting, stopping, restarting, inspecting, and removing containers.

The `docker run` command is used to create and start containers, while `docker create` and `docker start` separate these operations. Commands such as `docker ps`, `docker inspect`, and `docker stats` provide valuable information about container state, configuration, and resource consumption.

The `docker exec` command allows administrators to execute additional processes inside running containers, while `docker logs` provides access to application output captured by Docker's logging system.

Finally, proper container cleanup and persistent storage management help maintain reliable Docker environments without accidentally losing important application data.

**Additional Resources:**

- Docker Containers Documentation: https://docs.docker.com/get-started/docker-concepts/running-containers/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/container/
- Docker Run Reference: https://docs.docker.com/reference/cli/docker/container/run/
- Docker Exec Reference: https://docs.docker.com/reference/cli/docker/container/exec/
- Docker Logs Reference: https://docs.docker.com/reference/cli/docker/container/logs/
- Docker Logging Documentation: https://docs.docker.com/engine/logging/

---


## Docker Storage and Volumes

Docker provides several storage mechanisms for managing data inside containers and sharing files between containers and the host system.

Understanding Docker Storage is essential because containers are designed to be replaceable and disposable. Data stored only in a container's writable layer is normally removed when the container is deleted.

Docker addresses this problem through storage mechanisms such as:

- Container writable layers.
- Bind mounts.
- Docker volumes.
- Storage drivers.
- Temporary filesystems.

Each mechanism has different characteristics, use cases, performance implications, and management requirements.

In this section, we will explore how Docker stores container data, how to use bind mounts and volumes, and how storage drivers manage container filesystems.

### Understanding Container Storage

#### Understanding How Docker Stores Container Data

Docker uses a layered filesystem to provide storage for containerized applications.

When a container is created from an image, Docker combines the image's read-only layers with a writable layer belonging to that specific container.

The read-only layers contain the files and directories provided by the image, while the writable layer stores changes made during the container's lifetime.

A simplified container filesystem looks like this:

```text
+--------------------------------------+
|         Container Writable Layer     |
|                                      |
|       Files Created or Modified      |
+--------------------------------------+
|             Image Layer 3            |
|                Read Only             |
+--------------------------------------+
|             Image Layer 2            |
|                Read Only             |
+--------------------------------------+
|             Image Layer 1            |
|                Read Only             |
+--------------------------------------+
|               Base Image             |
|                Read Only             |
+--------------------------------------+
```

For example, consider an Ubuntu-based container:

```bash
docker run -it --name storage-test ubuntu:24.04 bash
```

Inside the container, create a file:

```bash
echo "Docker Storage Example" > /tmp/example.txt
```

Verify the file:

```bash
cat /tmp/example.txt
```

Exit the container:

```bash
exit
```

Start the container again:

```bash
docker start storage-test
```

Open a shell:

```bash
docker exec -it storage-test bash
```

Check whether the file still exists:

```bash
cat /tmp/example.txt
```

The file remains available because stopping a container does not remove its writable layer.

However, if you remove the container, its writable layer is removed as well:

```bash
docker rm -f storage-test
```

The data stored only in that writable layer is no longer available.

This is why persistent storage is important for applications that manage databases, user uploads, configuration files, or other important information.

#### Understanding the Container Writable Layer

Every container normally has its own writable layer.

This layer stores changes made to the container filesystem after it is created.

Examples include:

- Creating new files.
- Modifying existing files.
- Deleting files.
- Installing additional packages.
- Changing application configuration.
- Writing temporary application data.

The writable layer is separate from the image's read-only layers.

This allows multiple containers to use the same image without modifying the original image contents.

For example:

```bash
docker run -d --name app-one nginx
docker run -d --name app-two nginx
```

Both containers use the same Nginx image, but each has its own writable layer.

Changes made inside `app-one` do not automatically appear inside `app-two`.

Inspect changes made to a container:

```bash
docker diff app-one
```

The output identifies files and directories that have been added, changed, or deleted relative to the image.

Common markers include:

| Marker | Description |
|---|---|
| `A` | A file or directory was added. |
| `C` | A file or directory was changed. |
| `D` | A file or directory was deleted. |

The writable layer is useful for temporary changes, but it is not the recommended location for important persistent application data.

#### Understanding the Copy-on-Write Mechanism

Docker's layered filesystem commonly uses a mechanism called Copy-on-Write (CoW).

Copy-on-Write allows containers to share read-only image data while maintaining independent changes.

When a container reads a file from an image layer, Docker can access the existing read-only file without copying it into the writable layer.

When a container modifies a file that exists in a read-only layer, the storage driver may copy the file into the container's writable layer before applying the modification.

This process is commonly called copy-up.

For example:

```text
Original Image Layer
+--------------------------+
| /etc/example.conf        |
| Original Configuration  |
+--------------------------+
             |
             | Copy-on-Write
             v
Container Writable Layer
+--------------------------+
| /etc/example.conf        |
| Modified Configuration  |
+--------------------------+
```

The original image remains unchanged.

Other containers created from the same image continue using the original file.

The exact implementation depends on the selected storage driver.

Copy-on-Write provides several benefits:

- Efficient image sharing.
- Reduced duplication of unchanged files.
- Independent container filesystems.
- Faster container creation.
- Efficient image storage.

However, modifying large files through a writable container layer can introduce additional I/O overhead.

For applications that frequently write large amounts of data, volumes or bind mounts are generally more appropriate.

#### Understanding Persistent and Temporary Storage

Docker supports different storage mechanisms depending on the lifetime and location of the required data.

| Storage Type | Description | Typical Use Case |
|---|---|---|
| Writable Layer | Container-specific writable filesystem layer. | Temporary application changes. |
| Bind Mount | Maps a host filesystem path into a container. | Source code, configuration, and host-managed files. |
| Named Volume | Docker-managed persistent storage. | Databases and application data. |
| Anonymous Volume | Docker-created volume without an explicitly assigned name. | Application storage without a predefined volume name. |
| tmpfs Mount | Temporary filesystem stored in memory. | Temporary sensitive or short-lived data. |

The main differences concern ownership, lifecycle, location, and management.

For example:

- A writable layer belongs to a specific container.
- A bind mount uses a directory or file from the host.
- A volume is managed by Docker.
- A tmpfs mount stores temporary data in memory.

#### Understanding Bind Mounts and Volumes

Bind mounts and Docker volumes are two common ways to persist data outside the container writable layer.

Both allow containerized applications to access storage independently of the container's lifecycle.

However, their management models are different.

| Feature | Bind Mount | Docker Volume |
|---|---|---|
| Storage location | A specified host path. | Docker-managed storage location. |
| Management | Managed by the host administrator. | Managed through Docker. |
| Host path control | Explicitly selected. | Usually abstracted behind a volume name. |
| Portability | Depends on host directory structure. | Easier to reuse through Docker volume references. |
| Backup | Host filesystem backup tools. | Volume-aware backup procedures. |
| Typical use | Source code and configuration. | Databases and persistent application data. |

Use bind mounts when an application needs direct access to files managed on the host.

Use volumes when Docker-managed persistent storage is more appropriate.

#### Understanding tmpfs Mounts

A tmpfs mount provides temporary storage backed by memory rather than persistent disk storage.

Example:

```bash
docker run -d \
    --name temporary-app \
    --tmpfs /tmp \
    nginx
```

You can also use the `--mount` syntax:

```bash
docker run -d \
    --name temporary-app \
    --mount type=tmpfs,destination=/tmp \
    nginx
```

Configure a size limit:

```bash
docker run -d \
    --name temporary-app \
    --tmpfs /tmp:size=64m \
    nginx
```

The data stored in a tmpfs mount is temporary and is not preserved when the container stops or the mount disappears.

Common use cases include:

- Temporary application files.
- Runtime caches.
- Sensitive short-lived data.
- Temporary processing data.

**Important:** tmpfs consumes memory and may interact with host swap depending on the system configuration. It should not be treated as guaranteed non-persistent secret storage.

#### Understanding Storage Lifecycle

Different storage mechanisms have different lifecycles.

| Operation | Writable Layer | Bind Mount | Named Volume | tmpfs |
|---|---|---|---|---|
| Stop container | Preserved | Preserved | Preserved | Mount data is not a persistent backup. |
| Restart container | Preserved | Preserved | Preserved | Temporary data may not survive container recreation. |
| Remove container | Removed | Host files remain | Volume normally remains | Mount is removed. |
| Create a new container | New writable layer | Can reuse the same host path | Can reuse the same volume | New temporary filesystem. |

A particularly important distinction is that removing a container does not normally remove its named volumes or host files.

For example, create a named volume:

```bash
docker volume create app-data
```

Create a container using it:

```bash
docker run -d \
    --name app \
    --mount source=app-data,target=/data \
    nginx
```

Remove the container:

```bash
docker rm -f app
```

The named volume remains available:

```bash
docker volume ls
```

You can attach it to another container later.

#### Understanding Storage Permissions

Storage permissions are important when containers access host directories or Docker volumes.

Linux uses user IDs (UIDs), group IDs (GIDs), and filesystem permissions to control access.

For example:

```bash
docker run -d \
    --name app \
    --user 1000:1000 \
    nginx
```

This runs the container process with UID `1000` and GID `1000`, assuming the image and application support this configuration.

If the container writes to a bind mount, the host filesystem permissions determine whether the process can access the mounted files.

Inspect host directory permissions:

```bash
ls -ld ./data
```

Inspect ownership:

```bash
stat ./data
```

You may need to adjust ownership:

```bash
sudo chown -R 1000:1000 ./data
```

However, changing ownership recursively can affect many files and should be done carefully.

Some systems also use SELinux or AppArmor policies that can affect container access to mounted files.

For SELinux-enabled systems, Docker supports mount labeling options such as `:z` and `:Z` for bind mounts.

Example:

```bash
docker run -d \
    --name app \
    -v "$PWD/data:/data:Z" \
    nginx
```

- `:z` indicates that content may be shared among multiple containers.
- `:Z` applies a private label for the container.

These options are relevant to SELinux labeling and should not be confused with ordinary Linux file permissions.

**Important:** Do not disable SELinux simply because a bind mount fails. Investigate file ownership, permissions, mount labels, and security policies first.

### Working with Bind Mounts

#### What Is a Bind Mount?

A Bind Mount connects a file or directory on the Docker host to a location inside a container.

Unlike Docker volumes, bind mounts use an explicitly specified host filesystem path.

This allows applications running inside containers to access files stored directly on the host.

For example:

```bash
docker run -d \
    --name web-server \
    -v "$PWD/html:/usr/share/nginx/html" \
    nginx
```

In this example:

- `$PWD/html` is the host directory.
- `/usr/share/nginx/html` is the container directory.
- Nginx reads its website files from the mounted host directory.

Changes made to the host directory are visible inside the container, and changes made inside the container can affect the host directory.

Bind mounts are particularly useful for development environments.

#### Understanding Bind Mount Syntax

Docker supports two main syntaxes for configuring bind mounts.

**1. Using the -v Option**

Syntax:

```bash
docker run -v HOST_PATH:CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
    --name web-server \
    -v "$PWD/html:/usr/share/nginx/html" \
    nginx
```

You can specify read-only access:

```bash
docker run -d \
    --name web-server \
    -v "$PWD/html:/usr/share/nginx/html:ro" \
    nginx
```

The `ro` option prevents the container from writing to the mounted path through that mount.

**2. Using the --mount Option**

The `--mount` syntax is more explicit and generally easier to understand.

Syntax:

```bash
docker run --mount type=bind,source=HOST_PATH,target=CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
    --name web-server \
    --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html \
    nginx
```

Read-only example:

```bash
docker run -d \
    --name web-server \
    --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html,readonly \
    nginx
```

The main difference is that `--mount` makes the mount type and its options explicit.

For new configurations, `--mount` is often easier to read and maintain.

#### Creating a Bind Mount

Let's create a practical example using Nginx.

Create a project directory:

```bash
mkdir docker-bind-mount
cd docker-bind-mount
```

Create a directory for website files:

```bash
mkdir html
```

Create an HTML file:

```bash
nano html/index.html
```

Add the following content:

```html
<!DOCTYPE html>
<html>
<head>
    <title>RootBound</title>
</head>
<body>
    <h1>Welcome to RootBound!</h1>
    <p>This page is served from a Docker bind mount.</p>
</body>
</html>
```

Run an Nginx container:

```bash
docker run -d \
    --name bind-web \
    -p 8080:80 \
    --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html \
    nginx
```

Test the application:

```bash
curl http://localhost:8080
```

You should see the HTML content from the host directory.

The container is using the host's `html` directory as its website document root.

#### Understanding Two-Way File Synchronization

Bind mounts provide direct access to the same underlying host files.

For example, modify the HTML file on the host:

```bash
echo "<p>Updated from the host!</p>" >> html/index.html
```

Request the page again:

```bash
curl http://localhost:8080
```

The updated content should be visible without rebuilding the image or recreating the container.

You can also modify the file from inside the container if the mount is writable:

```bash
docker exec bind-web sh -c \
    'echo "<p>Updated from the container!</p>" >> /usr/share/nginx/html/index.html'
```

Check the host file:

```bash
cat html/index.html
```

The modification is visible on the host because both locations refer to the same underlying files.

This behavior is useful for development environments where application source code changes frequently.

#### Mounting a Single File

Bind mounts can also connect an individual host file to a container path.

Example:

```bash
mkdir docker-config
cd docker-config
```

Create a configuration file:

```bash
nano app.conf
```

Run a container with the file mounted:

```bash
docker run -d \
    --name config-test \
    --mount type=bind,source="$PWD/app.conf",target=/etc/app.conf,readonly \
    nginx
```

The application can read the mounted file from `/etc/app.conf`.

The actual target path must be appropriate for the application.

**Important:** Mounting a file over an existing file in the container hides the original file while the mount is active.

#### Understanding Read-Only Bind Mounts

Sometimes a container only needs to read files from the host.

In this situation, a read-only bind mount is preferable.

Example:

```bash
docker run -d \
    --name readonly-web \
    --mount type=bind,source="$PWD/html",target=/usr/share/nginx/html,readonly \
    nginx
```

The container can read website files but cannot modify them through that mount.

This helps protect host data from unintended changes.

Read-only mounts are useful for:

- Application configuration.
- Static website content.
- Certificates and public keys.
- Shared configuration directories.
- Read-only application resources.

A read-only mount does not make the entire container filesystem read-only. Other writable paths may still exist.

#### Understanding Bind Mount Propagation

Bind mount propagation controls how mount events are shared between the host and containers.

Common propagation modes include:

| Mode | Description |
|---|---|
| `private` | Mount events are not propagated in either direction. |
| `rprivate` | Recursive private propagation. |
| `shared` | Mount events are propagated between peer mounts. |
| `rshared` | Recursive shared propagation. |
| `slave` | Receives mount events from a master mount but does not propagate them back. |
| `rslave` | Recursive slave propagation. |

The default behavior for bind mounts is generally private propagation.

Propagation settings are important for specialized workloads that manage nested mounts, such as certain storage or system-management containers.

Example:

```bash
docker run -d \
    --name mount-test \
    --mount type=bind,source="$PWD/data",target=/data,bind-propagation=rshared \
    nginx
```

Recursive propagation options affect mount events for nested mount points as well.

Most ordinary application containers do not need custom mount propagation settings.

#### Handling Bind Mount Permissions

Bind mounts use the host filesystem's permissions and ownership.

For example, create a directory:

```bash
mkdir host-data
```

Inspect its permissions:

```bash
ls -ld host-data
```

Run a container as a non-root user:

```bash
docker run --rm \
    --user 1000:1000 \
    --mount type=bind,source="$PWD/host-data",target=/data \
    ubuntu:24.04 \
    sh -c 'touch /data/example.txt'
```

If the operation fails with a permission error, the host directory may not be writable by UID `1000`.

You can inspect the current host user:

```bash
id
```

Adjust ownership when appropriate:

```bash
sudo chown 1000:1000 host-data
```

Retry the command.

**Important:** Running a container as root does not automatically solve every permission problem. Filesystem permissions, user namespaces, SELinux labels, and mount restrictions can all affect access.

#### Understanding Bind Mount Limitations

Bind mounts are powerful, but they introduce several considerations.

**1. Host Path Dependency**

The container depends on a particular host path.

For example:

```text
/home/user/project/data
```

This path may not exist on another machine.

**2. Host File Access**

A container with writable access can modify or delete host files within the mounted path.

**3. Platform Differences**

Bind mount behavior may differ across Linux, macOS, Windows, and Docker Desktop environments.

**4. Permission Problems**

UIDs, GIDs, filesystem permissions, and security policies may prevent access.

**5. Existing Container Files Can Be Hidden**

Mounting a host directory over a non-empty container directory hides the original contents while the mount is active.

**6. Performance Considerations**

Bind mounts can have different performance characteristics depending on the host operating system and Docker environment.

#### Cleaning Up Bind Mount Containers

Stop and remove the example container:

```bash
docker stop bind-web
docker rm bind-web
```

The host directory remains:

```bash
ls -la html/
```

This demonstrates an important characteristic of bind mounts: removing the container does not remove the host files.

Only remove the host directory when you are certain the data is no longer needed.

### Managing Docker Volumes

#### What Is a Docker Volume?

A Docker Volume is a persistent storage mechanism managed by Docker.

Volumes store data outside a container's writable layer and can be reused by multiple containers.

Unlike bind mounts, volumes do not require the user to manage a specific host directory when attaching them to containers.

Docker normally stores local volumes under:

```text
/var/lib/docker/volumes/
```

For example:

```bash
docker volume create app-data
```

Docker creates a named volume called `app-data`.

You can attach it to a container:

```bash
docker run -d \
    --name app \
    --mount source=app-data,target=/data \
    nginx
```

Data stored in `/data` is stored in the Docker volume rather than the container writable layer.

**Important:** The default local volume storage location may differ when Docker uses a custom data root, a different storage backend, or a volume plugin.

#### Understanding Named Volumes

A named volume has an explicit name assigned by the user.

Example:

```bash
docker volume create database-data
```

Run a container using the volume:

```bash
docker run -d \
    --name database \
    --mount source=database-data,target=/var/lib/mysql \
    mysql:8.0
```

Named volumes are useful because:

- They are managed through Docker commands.
- They can survive container removal.
- They can be reused by multiple containers.
- They simplify persistent storage configuration.
- They can be backed up independently of container writable layers.
- They can be used with volume drivers.

The exact path inside the container depends on the application.

For example, database images commonly use specific data directories.

**Important:** Follow the database image's documentation when selecting mount points and initializing persistent data. Existing volumes may contain data created by an earlier database version.

#### Creating a Docker Volume

Use `docker volume create` to create a named volume.

Syntax:

```bash
docker volume create VOLUME_NAME
```

Example:

```bash
docker volume create app-data
```

Create another volume:

```bash
docker volume create database-data
```

Create a volume with a custom driver:

```bash
docker volume create \
    --driver local \
    local-data
```

The local driver is the default volume driver on ordinary Docker installations.

#### Listing Docker Volumes

Use:

```bash
docker volume ls
```

Example output:

```text
DRIVER    VOLUME NAME
local     app-data
local     database-data
local     backup-data
```

Display only volume names:

```bash
docker volume ls -q
```

Filter volumes by driver:

```bash
docker volume ls --filter driver=local
```

Filter dangling volumes:

```bash
docker volume ls --filter dangling=true
```

A dangling volume is not currently referenced by a container.

However, an unused volume may still contain important data.

#### Inspecting Docker Volumes

Use `docker volume inspect` to display detailed volume information.

Syntax:

```bash
docker volume inspect VOLUME_NAME
```

Example:

```bash
docker volume inspect app-data
```

The output typically contains:

- Volume name.
- Volume driver.
- Creation timestamp.
- Mount point.
- Driver-specific options.
- Labels.
- Scope.

Display only the mount point:

```bash
docker volume inspect \
    --format '{{.Mountpoint}}' \
    app-data
```

Display the volume driver:

```bash
docker volume inspect \
    --format '{{.Driver}}' \
    app-data
```

Display the creation timestamp:

```bash
docker volume inspect \
    --format '{{.CreatedAt}}' \
    app-data
```

These commands are useful for troubleshooting volume configuration and storage locations.

**Important:** The reported mount point is generally a host-side location managed by Docker or the volume driver. Accessing it directly may require elevated privileges and should not replace normal Docker volume management.

#### Mounting a Named Volume in a Container

Docker supports both `-v` and `--mount` syntax for volumes.

**Using -v:**

```bash
docker run -d \
    --name app \
    -v app-data:/data \
    nginx
```

**Using --mount:**

```bash
docker run -d \
    --name app \
    --mount type=volume,source=app-data,target=/data \
    nginx
```

The `--mount` syntax explicitly identifies the storage type and source.

It is generally easier to read when working with more complex mount configurations.

#### Writing Data to a Docker Volume

Let's create a practical example.

Create a volume:

```bash
docker volume create rootbound-data
```

Create a container using the volume:

```bash
docker run -it \
    --name volume-test \
    --mount source=rootbound-data,target=/data \
    ubuntu:24.04 \
    bash
```

Inside the container, create a file:

```bash
echo "Persistent Docker Data" > /data/example.txt
```

Create a directory:

```bash
mkdir /data/logs
```

Create another file:

```bash
echo "Application Log" > /data/logs/app.log
```

Verify the contents:

```bash
find /data -type f
```

Exit the container:

```bash
exit
```

Remove the container:

```bash
docker rm volume-test
```

The volume still exists:

```bash
docker volume ls
```

Create another container using the same volume:

```bash
docker run --rm \
    --mount source=rootbound-data,target=/data \
    ubuntu:24.04 \
    cat /data/example.txt
```

The original data remains available.

This demonstrates why volumes are useful for persistent application storage.

#### Sharing a Volume Between Containers

A Docker volume can be mounted into multiple containers.

Create a volume:

```bash
docker volume create shared-data
```

Create the first container:

```bash
docker run -d \
    --name writer \
    --mount source=shared-data,target=/data \
    ubuntu:24.04 \
    sleep infinity
```

Create the second container:

```bash
docker run -d \
    --name reader \
    --mount source=shared-data,target=/data,readonly \
    ubuntu:24.04 \
    sleep infinity
```

Write a file from the first container:

```bash
docker exec writer sh -c \
    'echo "Shared Volume Data" > /data/shared.txt'
```

Read the file from the second container:

```bash
docker exec reader cat /data/shared.txt
```

The second container can access the file because both containers use the same volume.

The `readonly` option prevents the second container from writing through its mount.

**Important:** Sharing a volume does not automatically provide application-level coordination or database consistency. Multiple applications writing to the same data directory may cause corruption if the application does not support concurrent access.

#### Understanding Anonymous Volumes

An anonymous volume is created without an explicitly assigned name.

For example:

```bash
docker run -d \
    --name anonymous-test \
    -v /data \
    nginx
```

Docker creates an anonymous volume and mounts it at `/data`.

List volumes:

```bash
docker volume ls
```

The volume receives an automatically generated identifier.

Anonymous volumes can also be created through Dockerfile `VOLUME` declarations.

They are useful when an image requires a persistent or externally managed data location but no explicit volume name is supplied.

However, named volumes are generally easier to identify, reuse, back up, and manage.

#### Understanding Volume Initialization

When an empty volume is mounted over a directory in a container image that already contains files, Docker normally copies the existing directory contents into the empty volume by default.

For example, an image may contain:

```text
/app/
├── config/
├── default.conf
└── data/
```

If an empty volume is mounted at `/app/data`, Docker may initialize that volume with the existing contents of the image directory.

This behavior helps applications initialize their storage directories.

You can disable this copy behavior with the `volume-nocopy` option.

Example:

```bash
docker run -d \
    --name app \
    --mount type=volume,source=app-data,target=/app/data,volume-nocopy \
    my-app
```

This is useful when you want an empty volume instead of copying the image's existing directory contents.

#### Using Volume Drivers

Docker supports volume drivers that allow volumes to use different storage backends.

The default driver is `local`.

Other drivers and plugins may provide:

- Network-attached storage.
- Distributed storage.
- Cloud storage integrations.
- Remote filesystems.
- Organization-managed storage systems.

List available Docker volume information:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect app-data
```

Create a volume with a selected driver:

```bash
docker volume create \
    --driver local \
    local-storage
```

Some drivers support additional options.

For example, a local volume can use a mount configuration to access a network filesystem when the required filesystem support and privileges are available.

Example using NFS:

```bash
docker volume create \
    --driver local \
    --opt type=nfs \
    --opt o=addr=192.0.2.10,rw \
    --opt device=:/exports/docker-data \
    nfs-data
```

In this example:

- `--driver local` selects the local volume driver.
- `--opt type=nfs` specifies the filesystem type.
- `addr=192.0.2.10` specifies the NFS server.
- `device=:/exports/docker-data` specifies the exported directory.
- `rw` requests read-write access.

The NFS client utilities and network connectivity must be available on the Docker host.

The NFS export must also be configured to allow access.

**Important:** Network volume behavior depends on the selected backend, permissions, network reliability, and storage configuration. Test it carefully before using it for production workloads.

#### Removing Docker Volumes

Use `docker volume rm` to remove a specific volume.

Syntax:

```bash
docker volume rm VOLUME_NAME
```

Example:

```bash
docker volume rm app-data
```

Docker normally refuses to remove a volume that is referenced by an existing container.

Inspect containers:

```bash
docker ps -a
```

Remove the containers that use the volume if they are no longer needed:

```bash
docker rm app
```

Then remove the volume:

```bash
docker volume rm app-data
```

**Warning:** Removing a volume permanently removes its stored data when the backend deletes that data. Always verify that the volume is no longer needed.

#### Removing Unused Volumes

Docker can remove unused anonymous and named local volumes using:

```bash
docker volume prune
```

Docker asks for confirmation before removing eligible unused volumes.

To skip confirmation:

```bash
docker volume prune -f
```

By default, volume pruning focuses on unused anonymous volumes.

To include unused named volumes:

```bash
docker volume prune -a
```

Use this option carefully.

A named volume can be unused by every current container and still contain valuable data needed for a future deployment or recovery.

You can inspect available volumes before cleanup:

```bash
docker volume ls
```

Inspect individual volumes:

```bash
docker volume inspect app-data
```

#### Backing Up Docker Volumes

Docker volumes often contain important application data.

For example, database volumes may contain:

- Database files.
- User records.
- Application state.
- Transaction logs.
- Configuration data.

A simple way to back up a local Docker volume is to mount it into a temporary container and create an archive.

First, create a backup directory on the host:

```bash
mkdir -p backups
```

Run a temporary backup container:

```bash
docker run --rm \
    --mount source=app-data,target=/data,readonly \
    --mount type=bind,source="$PWD/backups",target=/backup \
    ubuntu:24.04 \
    tar -czf /backup/app-data.tar.gz -C /data .
```

This command:

1. Mounts the Docker volume at `/data` in read-only mode.
2. Mounts the host backup directory at `/backup`.
3. Creates a compressed archive of the volume contents.
4. Removes the temporary container after completion.

Verify the backup:

```bash
ls -lh backups/
```

Inspect the archive:

```bash
tar -tzf backups/app-data.tar.gz
```

**Important:** A filesystem archive is not automatically a consistent application backup. For databases, use application-native backup procedures or stop/quiesce writes appropriately before copying data. The volume should also be restored and tested periodically.

#### Restoring Docker Volumes from Backups

Create a new volume:

```bash
docker volume create restored-data
```

Restore the archive:

```bash
docker run --rm \
    --mount source=restored-data,target=/data \
    --mount type=bind,source="$PWD/backups",target=/backup,readonly \
    ubuntu:24.04 \
    tar -xzf /backup/app-data.tar.gz -C /data
```

Verify the restored contents:

```bash
docker run --rm \
    --mount source=restored-data,target=/data,readonly \
    ubuntu:24.04 \
    find /data -type f
```

The restored volume can now be attached to a container.

Make sure the restored files have the correct ownership and permissions for the application.

#### Understanding Docker Volume Plugins

Docker volume plugins allow external storage systems to integrate with Docker.

They can provide storage that is not limited to the local host filesystem.

Examples of possible integrations include:

- Network storage systems.
- Distributed filesystems.
- Cloud storage providers.
- Enterprise storage platforms.

Volume plugins can be used when applications need storage shared across hosts or when storage must be managed by an external platform.

However, plugin availability and compatibility depend on the Docker environment.

For production use, consider:

- Storage availability.
- Network latency.
- Failure recovery.
- Access permissions.
- Backup and restore procedures.
- Data encryption.
- Driver maintenance.
- Compatibility with the Docker Engine version.

### Understanding Storage Drivers

#### What Is a Docker Storage Driver?

A Docker Storage Driver manages the container image layers and writable container layers.

It provides the filesystem mechanisms needed to create, access, and modify container filesystems.

Storage drivers allow Docker to share image layers efficiently while maintaining separate writable layers for individual containers.

They are responsible for operations such as:

- Managing image layers.
- Creating container writable layers.
- Combining filesystem layers.
- Handling copy-up operations.
- Removing container filesystem layers.
- Managing storage metadata.

Storage drivers are different from volume drivers.

A storage driver manages the layered container filesystem, while a volume driver manages persistent volumes.

| Storage Driver | Volume Driver |
|---|---|
| Manages image and container filesystem layers. | Manages Docker volumes. |
| Handles the container writable layer. | Provides persistent storage. |
| Implements layered filesystem behavior. | Provides storage backends for mounted data. |
| Examples include overlay2 and btrfs. | Examples include local and external volume plugins. |

#### Understanding the Overlay Filesystem

OverlayFS is a union filesystem that combines multiple directories into a single merged view.

Docker can use OverlayFS to combine read-only image layers with a writable container layer.

A simplified OverlayFS structure includes:

- Lower directories: Read-only image layers.
- Upper directory: Writable container changes.
- Work directory: Internal filesystem operations.
- Merged directory: The combined filesystem visible to the container.

Conceptually:

```text
+-----------------------------------+
|          Merged Directory         |
|                                   |
|      Container Filesystem View    |
+-----------------------------------+
                 |
          +------+------+
          |             |
          v             v
+----------------+  +----------------+
| Upper Directory|  | Lower Directories|
|                |  |                  |
| Writable Layer |  | Read-only Layers|
+----------------+  +----------------+
          |
          v
+----------------+
|  Work Directory|
| Internal Data  |
+----------------+
```

When a container modifies a file from a lower layer, OverlayFS may copy the file into the upper directory before modifying it.

This is the copy-up operation.

When a container deletes a file that exists in a lower layer, OverlayFS uses metadata such as whiteouts to hide the original file from the merged view.

The original image layer remains unchanged.

#### Understanding overlay2

`overlay2` was historically the common OverlayFS storage driver used by Docker Engine on Linux.

It uses the Linux OverlayFS filesystem to manage image and container layers.

Its main characteristics include:

- Efficient sharing of read-only image layers.
- Support for writable container layers.
- Copy-on-Write behavior.
- Reduced duplication of common image data.
- Efficient container creation.

You can inspect the Docker storage driver:

```bash
docker info --format '{{.Driver}}'
```

Example output:

```text
overlay2
```

You can also inspect storage information:

```bash
docker info
```

Look for:

```text
Storage Driver: overlay2
```

The exact output depends on the Docker Engine version and storage configuration.

**Important:** Modern Docker Engine installations may use the containerd image store and snapshotters instead of the classic graph-driver architecture. Do not assume every current Docker installation uses `overlay2`.

#### Understanding Other Storage Drivers

Docker has supported several storage drivers over time.

Common examples include:

| Storage Driver | Description |
|---|---|
| `overlay2` | Uses OverlayFS for layered container filesystems. |
| `fuse-overlayfs` | Provides OverlayFS-like functionality through FUSE, often useful in rootless environments. |
| `btrfs` | Uses Btrfs filesystem features for snapshots and subvolumes. |
| `zfs` | Uses ZFS datasets and snapshots. |
| `devicemapper` | Uses device-mapper thin provisioning. |
| `vfs` | Copies complete directory trees without layered filesystem optimizations. |

Some drivers are legacy or limited to specific environments.

For example:

- `devicemapper` is a legacy storage driver in Docker Engine.
- `aufs` is an older driver with limited modern support.
- `btrfs` and `zfs` require appropriate backing filesystems.
- `fuse-overlayfs` may be used in rootless configurations.
- `vfs` is useful for compatibility and testing but can consume significantly more storage.

The best choice depends on the operating system, kernel, filesystem, Docker configuration, and supported storage architecture.

#### Understanding the VFS Storage Driver

The `vfs` driver is a simple storage driver that does not use a layered union filesystem.

Instead, it creates independent directory copies.

For example, when a container is created, Docker copies the relevant filesystem content into a new directory.

This makes the implementation easier to understand and useful for testing.

However, it has disadvantages:

- Higher disk usage.
- Slower image operations.
- More filesystem copying.
- Less efficient storage sharing.

Because of these limitations, `vfs` is generally not the preferred driver for production workloads.

#### Understanding Storage Driver Selection

Docker selects a compatible storage mechanism based on the available environment and configuration.

The selected driver depends on factors such as:

- Linux kernel support.
- Host filesystem.
- Docker Engine version.
- Storage configuration.
- Rootless or rootful operation.
- Containerd image store configuration.

Inspect the current storage configuration:

```bash
docker info
```

Display the storage driver:

```bash
docker info --format '{{.Driver}}'
```

Display Docker's root directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

Display the driver status:

```bash
docker info --format '{{json .DriverStatus}}'
```

The output helps identify the active storage implementation and its supported features.

#### Understanding Storage Driver Performance

Storage drivers can affect container performance.

Important performance considerations include:

**1. Read Performance**

Reading files from shared image layers can be efficient because multiple containers can reuse the same read-only content.

**2. Write Performance**

Writes to the container writable layer may involve additional filesystem operations.

**3. Copy-on-Write Overhead**

Modifying large files can trigger copy-up operations, increasing I/O and storage consumption.

**4. Metadata Operations**

Applications that create and delete many small files may be affected by filesystem metadata performance.

**5. Storage Capacity**

Different drivers have different storage allocation and accounting characteristics.

For applications that frequently modify large files, such as databases, using volumes instead of the container writable layer is generally recommended.

#### Understanding the Difference Between Storage Drivers and Volumes

One of the most important concepts in Docker storage is understanding that storage drivers and volumes solve different problems.

Consider the following example:

```bash
docker run -d \
    --name database \
    --mount source=database-data,target=/var/lib/mysql \
    mysql:8.0
```

In this example:

- The storage driver manages the image layers and container writable layer.
- The volume driver manages the `database-data` volume.
- The database writes its persistent files to the mounted volume.
- Removing the container does not normally remove the named volume.

This separation allows Docker to manage container filesystems and persistent application data independently.

#### Understanding the Containerd Image Store and Snapshotters

Modern Docker Engine installations can use containerd for image management and snapshot-based filesystem operations.

Containerd uses snapshotters to manage filesystem snapshots and container root filesystem mounts.

A snapshotter provides functionality similar to the layered filesystem management performed by traditional Docker storage drivers.

Important concepts include:

- **Content Store:** Stores image content such as blobs.
- **Snapshots:** Represent filesystem states used to construct container filesystems.
- **Snapshotters:** Manage the snapshots and their filesystem representation.
- **Containerd:** Manages container lifecycle and related runtime operations.

Common snapshotter implementations include:

- OverlayFS snapshotter.
- Native snapshotter.
- Btrfs snapshotter.
- ZFS snapshotter.

The exact available snapshotters depend on the containerd installation and its configuration.

This architecture is important because modern container storage is not always represented by the traditional Docker graph-driver model.

#### Understanding Docker Storage Locations

Docker stores its internal data in a directory called the Docker data root.

On many Linux installations, the default location is:

```text
/var/lib/docker/
```

The actual location can be different.

Check it:

```bash
docker info --format '{{.DockerRootDir}}'
```

The Docker data root can contain:

- Image data.
- Container metadata.
- Container filesystem data.
- Volume metadata.
- Build cache.
- Network-related state.

The exact directory structure depends on the storage backend and Docker configuration.

For example, the classic storage driver may use directories under:

```text
/var/lib/docker/overlay2/
```

Do not assume this path exists or directly manipulate its contents.

**Important:** Never manually delete files from Docker's internal storage directories to free space. Use Docker's management commands and supported storage-management procedures.

#### Changing Docker's Data Root

Docker allows administrators to configure a different data root.

The setting is commonly configured through:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "data-root": "/mnt/docker-data"
}
```

After changing the configuration, Docker needs to be restarted.

However, simply changing `data-root` does not automatically migrate existing Docker images, containers, and volumes.

A proper migration generally requires:

1. Planning the destination filesystem.
2. Ensuring sufficient disk capacity.
3. Stopping Docker workloads.
4. Stopping the Docker daemon.
5. Backing up existing Docker data.
6. Copying or migrating the existing data while preserving ownership, permissions, and required filesystem metadata.
7. Updating the daemon configuration.
8. Starting Docker.
9. Verifying images, containers, and volumes.
10. Testing applications before removing the old backup.

For example, administrators may use tools such as `rsync` to copy data while preserving filesystem attributes.

**Warning:** Changing Docker's storage root is an administrative operation that can make existing containers and images unavailable if performed incorrectly. Always maintain a verified backup and a recovery plan.

#### Understanding Storage Driver Limitations

Storage drivers have several limitations that administrators should understand.

- Writable layers are not ideal for large persistent datasets.
- Copy-on-Write can introduce write overhead.
- Storage driver compatibility depends on the host environment.
- Different drivers have different performance characteristics.
- Direct modification of Docker's internal storage directories is unsafe.
- Storage driver changes may require migration or recreation of Docker data.
- Storage drivers do not replace volume-based persistence.
- Container storage does not automatically provide application-level backup consistency.

For most stateful applications, use Docker volumes or bind mounts for persistent data.

#### Best Practices for Docker Storage Management

Follow these practices when managing Docker storage:

1. Use named volumes for important persistent application data.
2. Use bind mounts when direct host filesystem access is required.
3. Avoid storing important data only in container writable layers.
4. Use read-only mounts whenever write access is unnecessary.
5. Understand ownership and permissions before mounting host directories.
6. Use application-aware backup procedures for databases.
7. Test volume restoration regularly.
8. Monitor Docker disk usage.
9. Remove unused volumes only after checking their contents.
10. Avoid manually modifying Docker's internal storage directories.
11. Use appropriate storage drivers for the host environment.
12. Understand the performance impact of Copy-on-Write.
13. Keep container images and writable layers as small as practical.
14. Protect sensitive data stored in volumes.
15. Plan Docker storage migrations carefully.

#### Common Docker Storage Commands

| Command | Description |
|---|---|
| `docker volume create NAME` | Create a named volume. |
| `docker volume ls` | List Docker volumes. |
| `docker volume inspect NAME` | Display volume information. |
| `docker volume rm NAME` | Remove a volume. |
| `docker volume prune` | Remove unused anonymous volumes. |
| `docker volume prune -a` | Remove unused named and anonymous volumes. |
| `docker run -v HOST:CONTAINER IMAGE` | Create a container with a mount. |
| `docker run --mount ... IMAGE` | Create a container with an explicit mount configuration. |
| `docker diff CONTAINER` | Display container filesystem changes. |
| `docker info` | Display Docker storage information. |
| `docker system df` | Display Docker disk usage. |
| `docker system df -v` | Display detailed Docker disk usage. |

#### Summary

Docker Storage provides several mechanisms for managing application data and container filesystems.

Every container has a writable layer on top of its image layers, but data stored only in that layer is removed when the container is deleted.

Bind mounts provide direct access to host files and directories, making them useful for development and host-managed configuration. Docker volumes provide Docker-managed persistent storage and are commonly used for databases and other stateful applications.

Storage drivers manage image and container filesystem layers, while volume drivers manage persistent storage. Understanding the difference between these mechanisms is essential for building reliable and efficient containerized environments.

By selecting the appropriate storage mechanism, managing permissions, configuring backups, and monitoring disk usage, administrators can protect application data and maintain healthy Docker systems.

**Additional Resources:**

- Docker Storage Documentation: https://docs.docker.com/engine/storage/
- Docker Volumes: https://docs.docker.com/engine/storage/volumes/
- Bind Mounts: https://docs.docker.com/engine/storage/bind-mounts/
- tmpfs Mounts: https://docs.docker.com/engine/storage/tmpfs/
- Docker Storage Drivers: https://docs.docker.com/engine/storage/drivers/
- Docker CLI Volume Reference: https://docs.docker.com/reference/cli/docker/volume/
- Docker Engine Configuration: https://docs.docker.com/engine/daemon/

---


## Docker Networking

Docker Networking provides the infrastructure required for containers to communicate with each other, access external networks, and expose application services to users.

Docker uses network interfaces, virtual Ethernet devices, bridges, routing, IP addresses, and network address translation (NAT) to establish communication between containers and external systems.

Understanding Docker Networking is essential when deploying multi-container applications, databases, web servers, microservices, and distributed systems.

In this section, we will explore container networking fundamentals, Docker network drivers, network creation and management, port publishing, and network connectivity inspection.

### Understanding Container Networking

#### Understanding Container Networking

Container networking allows Docker containers to communicate with:

- Other containers on the same network.
- Containers connected to different networks through appropriate routing.
- The Docker host.
- External systems and services.
- Applications running outside Docker.

Docker provides network isolation by default. Each container can have its own network interfaces, IP addresses, routing tables, and network configuration.

Docker manages these resources through its networking components and the underlying Linux networking facilities.

For example, when a container is created:

```bash
docker run -d --name web nginx
```

Docker normally connects it to the default bridge network unless another network is specified.

The container receives network configuration that allows it to communicate through the Docker host.

Inspect the container:

```bash
docker inspect web
```

Display only its network configuration:

```bash
docker inspect \
    --format '{{json .NetworkSettings.Networks}}' \
    web
```

The output may include:

- Network name.
- Container IP address.
- Gateway address.
- Network ID.
- MAC address.
- Network endpoint information.

The exact output depends on the Docker version and network configuration.

#### Understanding Network Namespaces

Docker uses Linux network namespaces to provide network isolation between containers.

A network namespace provides an independent network environment with its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- Firewall-related network state.
- Network protocol configuration.
- Network socket and port namespace.

This allows different containers to use the same internal port numbers without necessarily conflicting with each other.

For example:

```bash
docker run -d --name web-one nginx
docker run -d --name web-two nginx
```

Both containers can listen on port `80` internally.

Their network namespaces are separate, so their internal listening ports do not automatically conflict.

However, publishing both containers on the same host IP address and port would create a host-side port conflict.

For example, the following two commands cannot normally publish the same host address and TCP port simultaneously:

```bash
docker run -d -p 8080:80 --name web-one nginx
docker run -d -p 8080:80 --name web-two nginx
```

The second container cannot claim the same host endpoint while the first one is using it.

#### Understanding Virtual Ethernet Interfaces

Docker commonly uses virtual Ethernet pairs, also called veth pairs, to connect container network namespaces to a host-side network.

A veth pair consists of two connected virtual network interfaces.

Packets transmitted through one end are received by the other end.

A simplified bridge network looks like this:

```text
              External Network
                     |
                Docker Host
                     |
              Docker Bridge
                docker0
               /       \
              /         \
          veth1         veth2
            |             |
        Container 1   Container 2
        eth0          eth0
```

In this architecture:

- Each container has its own network interface, commonly named `eth0`.
- Each container interface is connected to one end of a veth pair.
- The host-side veth interfaces connect to a Docker bridge.
- The bridge forwards traffic between connected containers.
- Routing and NAT can provide access to external networks.

Interface names and the exact implementation may differ between Docker network drivers.

Inspect host network interfaces:

```bash
ip link show
```

Display Docker bridge information:

```bash
ip addr show docker0
```

List container network interfaces:

```bash
docker exec web ip addr
```

The `ip` command must be available inside the container. Minimal images may not include it.

#### Understanding Container IP Addresses

Docker assigns IP addresses to containers according to the network they join.

For example:

```bash
docker network inspect bridge
```

The output contains network configuration such as:

```json
{
  "Name": "bridge",
  "IPAM": {
    "Config": [
      {
        "Subnet": "172.17.0.0/16",
        "Gateway": "172.17.0.1"
      }
    ]
  }
}
```

This is an illustrative example. Actual addresses depend on Docker's network configuration and available subnets.

Inspect a container's IP address:

```bash
docker inspect \
    --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
    web
```

You can also inspect the complete network configuration:

```bash
docker inspect web
```

Container IP addresses are generally assigned dynamically.

They may change when a container is removed and recreated.

For this reason, applications should generally use Docker network names and service discovery rather than relying on manually configured container IP addresses.

#### Understanding Container-to-Container Communication

Containers connected to the same user-defined bridge network can communicate with each other.

Docker provides automatic DNS-based service discovery on user-defined networks.

For example, create a network:

```bash
docker network create app-network
```

Start two containers:

```bash
docker run -d \
    --name web \
    --network app-network \
    nginx
```

```bash
docker run -d \
    --name app \
    --network app-network \
    ubuntu:24.04 \
    sleep infinity
```

Install a connectivity testing utility in the application container if necessary:

```bash
docker exec app apt-get update
docker exec app apt-get install -y curl
```

Test communication using the container name:

```bash
docker exec app curl http://web
```

Docker's embedded DNS resolves the name `web` to the appropriate container address on the shared user-defined network.

This is especially useful for multi-container applications.

For example:

```text
+----------------------+
|   Docker Network     |
|     app-network      |
|                      |
|  +----------------+  |
|  | Web Container  |  |
|  | Nginx :80      |  |
|  +----------------+  |
|          ^           |
|          |           |
|  +----------------+  |
|  | App Container  |  |
|  | Application    |  |
|  +----------------+  |
+----------------------+
```

The application container can reach the web container through its Docker network name.

#### Understanding Docker DNS

Docker provides an embedded DNS server for containers connected to user-defined networks.

The embedded DNS server commonly uses the address:

```text
127.0.0.11
```

It allows containers to resolve names of other containers and network aliases on the same user-defined network.

For example:

```bash
docker run -d \
    --name database \
    --network app-network \
    mysql:8.0
```

Another container on the same network can use:

```text
database
```

as the hostname.

You can inspect DNS configuration inside a container:

```bash
docker exec app cat /etc/resolv.conf
```

Test name resolution:

```bash
docker exec app getent hosts database
```

The `getent` command uses the container's configured name-resolution system.

Important considerations:

- Automatic container-name resolution is available on user-defined networks.
- The default bridge network does not provide the same automatic name-based discovery behavior.
- Network aliases allow additional names to identify a container.
- DNS resolution depends on network membership and the availability of the target container.
- External DNS resolution depends on the container's network configuration and upstream DNS services.

#### Understanding Network Isolation

Docker networks provide logical separation between groups of containers.

Containers attached to different isolated bridge networks do not automatically communicate through Docker's network-level connectivity.

For example:

```bash
docker network create frontend
docker network create backend
```

Create a container in the frontend network:

```bash
docker run -d \
    --name web \
    --network frontend \
    nginx
```

Create a container in the backend network:

```bash
docker run -d \
    --name database \
    --network backend \
    mysql:8.0
```

The containers are attached to different networks.

They cannot automatically resolve or communicate with each other through those isolated Docker bridge networks.

A container can be connected to multiple networks when communication between network segments is required.

Network isolation helps implement application architectures such as:

- Frontend and backend separation.
- Database network isolation.
- Microservice communication boundaries.
- Development and testing environments.
- Restricted application networks.

However, network isolation alone should not be treated as a complete security boundary. Host-level firewall rules, published ports, routing, and container privileges must also be considered.

#### Understanding Host and Container Networking

A container normally has a network namespace separate from the host.

This means:

- The container has its own network interfaces.
- The container has its own IP configuration.
- Its internal listening ports are separate from host ports.
- Docker manages connectivity between the container and other network endpoints.

For example, an Nginx container may listen on:

```text
0.0.0.0:80
```

inside its own network namespace.

The service is not automatically accessible through the host's port `80`.

To expose it, you normally publish a port:

```bash
docker run -d \
    --name web \
    -p 8080:80 \
    nginx
```

Now the application can be accessed through the host's published port:

```text
http://localhost:8080
```

Port publishing and network driver behavior are explained in detail later in this section.

### Working with Docker Network Drivers

#### Understanding Docker Network Drivers

A Docker Network Driver determines how containers connect to networks and how network communication is implemented.

Different drivers provide different networking capabilities and isolation models.

Docker includes several built-in network drivers.

The most common drivers are:

| Driver | Description | Typical Use Case |
|---|---|---|
| bridge | Connects containers through a virtual bridge on one Docker host. | Applications running on a single host. |
| host | Shares the host's network namespace. | Applications that require direct host networking. |
| none | Disables normal container network connectivity. | Isolated workloads. |
| overlay | Connects containers across multiple Docker hosts. | Multi-host and Swarm networking. |
| ipvlan | Connects containers through IPvlan interfaces. | Advanced host and external network integration. |
| macvlan | Assigns containers their own MAC addresses on a physical network. | Direct physical network integration. |

List available Docker networks:

```bash
docker network ls
```

Display details about a specific network:

```bash
docker network inspect bridge
```

The network driver determines important networking characteristics, including connectivity, isolation, and address assignment.

#### Understanding the Bridge Network Driver

The bridge driver is one of the most commonly used Docker network drivers on Linux.

It creates a virtual bridge on the Docker host and connects containers through virtual Ethernet interfaces.

Docker's default bridge network is usually named:

```text
bridge
```

Inspect it:

```bash
docker network inspect bridge
```

Run a container using the default bridge:

```bash
docker run -d \
    --name bridge-web \
    nginx
```

Inspect its network configuration:

```bash
docker inspect bridge-web
```

The container receives an IP address from the default bridge network's configured subnet.

The host can use its networking configuration to forward traffic between containers and external networks.

**Important:** The default bridge network and user-defined bridge networks have different service discovery behavior. User-defined bridge networks provide automatic DNS resolution by container name and are generally preferred for application deployments.

#### Understanding User-Defined Bridge Networks

A user-defined bridge network is a bridge network created explicitly by the administrator.

Example:

```bash
docker network create app-network
```

Create containers connected to it:

```bash
docker run -d \
    --name web \
    --network app-network \
    nginx
```

```bash
docker run -d \
    --name app \
    --network app-network \
    ubuntu:24.04 \
    sleep infinity
```

The containers can communicate through their names.

Test the connection:

```bash
docker exec app getent hosts web
```

User-defined bridge networks provide:

- Automatic DNS-based service discovery.
- Better network isolation.
- Easier container grouping.
- Dynamic container attachment and detachment.
- Configurable subnets and gateways.
- Network aliases.

They are generally the preferred choice for connecting related containers on a single Docker host.

#### Understanding the Host Network Driver

The host driver allows a container to share the host's network namespace.

Unlike bridge networking, the container does not receive an independent network namespace for ordinary network interfaces.

Run a container using host networking:

```bash
docker run -d \
    --name host-web \
    --network host \
    nginx
```

With host networking on Linux, the Nginx service listens directly on the host network.

If Nginx listens on port `80`, it uses the host's port `80`.

No separate port publishing is required.

For example:

```bash
curl http://localhost:80
```

Host networking has several characteristics:

- The container shares the host's network namespace.
- The container uses host network interfaces.
- Container ports are not isolated from host ports.
- Port publishing options such as `-p` are unnecessary and ignored for host networking.
- Port conflicts can occur with host applications or other containers using the same host network.

Host networking can be useful for specialized networking workloads or applications that need direct access to host networking.

However, it reduces network isolation and should be used carefully.

**Important:** Host networking behavior differs across Docker platforms. The traditional host network driver is primarily associated with Linux. Docker Desktop support and implementation details depend on the version and platform.

#### Understanding the None Network Driver

The `none` driver disables normal container network connectivity.

A container using this driver receives only the loopback interface for its own network namespace.

Example:

```bash
docker run -d \
    --name isolated \
    --network none \
    ubuntu:24.04 \
    sleep infinity
```

Inspect its interfaces:

```bash
docker exec isolated ip addr
```

If the image does not contain the `ip` command, install the appropriate networking utility or inspect the namespace from the host.

The container should have its loopback interface but no ordinary Docker-managed external network interface.

The none driver is useful for:

- Isolated processing tasks.
- Offline workloads.
- Security-sensitive operations.
- Applications that do not need network access.
- Testing network isolation.

Remember that network isolation does not prevent every possible form of data exchange with the host. Mounted files, shared resources, and privileged container configurations must also be considered.

#### Understanding the Overlay Network Driver

The overlay driver connects containers across multiple Docker hosts.

It creates a logical network that can span several Docker Engine instances.

Overlay networking is commonly associated with Docker Swarm services.

A simplified architecture looks like this:

```text
+-------------------------+       +-------------------------+
|       Docker Host 1     |       |       Docker Host 2     |
|                         |       |                         |
|  +-------------------+  |       |  +-------------------+  |
|  | Container A       |  |       |  | Container B       |  |
|  +-------------------+  |       |  +-------------------+  |
|           |             |       |           |             |
|  +-------------------+  |       |  +-------------------+  |
|  | Overlay Network   |--+-------+--| Overlay Network   |  |
|  +-------------------+  |       |  +-------------------+  |
|                         |       |                         |
+-------------------------+       +-------------------------+
```

Overlay networks can use encapsulation to transport container traffic between hosts.

Create an overlay network in a Docker Swarm environment:

```bash
docker network create \
    --driver overlay \
    app-overlay
```

For an overlay network used by standalone containers rather than Swarm services, attachable networking may be enabled:

```bash
docker network create \
    --driver overlay \
    --attachable \
    app-overlay
```

Overlay networking generally requires Docker Swarm initialization or an existing Swarm cluster.

Initialize a Swarm on a suitable test host:

```bash
docker swarm init
```

Inspect the network:

```bash
docker network inspect app-overlay
```

Overlay networking is useful for:

- Distributed applications.
- Multi-host container communication.
- Docker Swarm services.
- Microservices deployed across several Docker hosts.

**Important:** Overlay networking requires appropriate host connectivity and firewall configuration. Swarm communication commonly uses TCP port `2377` for cluster management, TCP and UDP port `7946` for node communication, and UDP port `4789` for VXLAN overlay traffic. These are typical default requirements; actual requirements depend on the configuration and environment.

#### Understanding the Macvlan Network Driver

The macvlan driver allows containers to appear as separate devices on a physical network.

Each connected container can receive its own MAC address.

This allows containers to communicate with external devices through the physical network without relying on the traditional Docker bridge and NAT model.

Create a macvlan network:

```bash
docker network create \
    --driver macvlan \
    --subnet=192.168.1.0/24 \
    --gateway=192.168.1.1 \
    -o parent=eth0 \
    macvlan-network
```

In this example:

- `--driver macvlan` selects the macvlan driver.
- `--subnet` defines the network address range.
- `--gateway` specifies the gateway.
- `parent=eth0` identifies the host's parent interface.
- `macvlan-network` is the network name.

The subnet and gateway are examples only. They must match the actual network configuration.

Run a container:

```bash
docker run -d \
    --name macvlan-app \
    --network macvlan-network \
    nginx
```

Inspect its network configuration:

```bash
docker inspect macvlan-app
```

Macvlan is useful when:

- Containers need addresses from an existing LAN.
- External systems must communicate directly with containers.
- Applications require separate MAC addresses.
- Legacy applications expect physical network devices.

Limitations include:

- Network infrastructure must support the required MAC addresses.
- Switch security policies may restrict additional MAC addresses.
- Wireless interfaces often do not support the expected macvlan behavior.
- Host-to-container communication through the same macvlan parent may require additional configuration.
- Address allocation must avoid conflicts with existing devices.

**Important:** Never assign a container an IP address already used by another device.

#### Understanding the IPvlan Network Driver

The ipvlan driver provides another way to connect containers to an external network.

Unlike macvlan, IPvlan can share the parent interface's MAC address while assigning different IP addresses to containers.

This can be useful in environments where network infrastructure limits the number of MAC addresses associated with a physical interface.

Docker supports different IPvlan modes, including:

- L2 mode.
- L3 mode.

**IPvlan L2 Mode**

In L2 mode, containers communicate through a shared Layer 2 network.

Example:

```bash
docker network create \
    --driver ipvlan \
    --subnet=192.168.1.0/24 \
    --gateway=192.168.1.1 \
    -o parent=eth0 \
    -o ipvlan_mode=l2 \
    ipvlan-l2
```

**IPvlan L3 Mode**

L3 mode uses Layer 3 routing behavior rather than traditional shared Layer 2 connectivity.

Example:

```bash
docker network create \
    --driver ipvlan \
    --subnet=192.168.10.0/24 \
    -o parent=eth0 \
    -o ipvlan_mode=l3 \
    ipvlan-l3
```

L3 configurations require appropriate routing between the container subnet and the surrounding network.

IPvlan is useful for advanced networking environments where IP-based separation is required without assigning a unique MAC address to every container.

#### Comparing Docker Network Drivers

The following table summarizes the main differences:

| Driver | Network Isolation | Multi-Host | Typical Use |
|---|---|---|---|
| bridge | Separate container network | No, not by itself | Single-host applications. |
| host | Shares host network namespace | Host-dependent | Direct host networking. |
| none | No ordinary external network | No | Network-isolated containers. |
| overlay | Logical distributed network | Yes | Swarm and multi-host services. |
| macvlan | Separate MAC and IP identity | External LAN integration | Direct LAN connectivity. |
| ipvlan | Shared parent MAC with separate IPs | External routed integration | Advanced network environments. |

Choosing a network driver depends on the application's communication requirements, security model, network architecture, and deployment environment.

### Creating and Managing Docker Networks

#### Listing Docker Networks

Use `docker network ls` to list all Docker networks.

Command:

```bash
docker network ls
```

Example output:

```text
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
b2c3d4e5f6a1   host      host      local
c3d4e5f6a1b2   none      null      local
```

The default Docker networks are usually:

- `bridge`
- `host`
- `none`

Additional networks appear when created by administrators or applications.

Display only network names:

```bash
docker network ls --format '{{.Name}}'
```

Filter by driver:

```bash
docker network ls --filter driver=bridge
```

Filter by scope:

```bash
docker network ls --filter scope=local
```

#### Creating a Docker Network

Use `docker network create` to create a network.

Syntax:

```bash
docker network create NETWORK_NAME
```

Example:

```bash
docker network create app-network
```

Docker creates a user-defined bridge network by default on a typical standalone Linux Docker Engine installation.

Verify it:

```bash
docker network ls
```

Inspect it:

```bash
docker network inspect app-network
```

#### Creating a Network with a Specific Driver

You can explicitly select the network driver.

Example:

```bash
docker network create \
    --driver bridge \
    custom-bridge
```

Create a network using another driver:

```bash
docker network create \
    --driver bridge \
    development-network
```

For advanced drivers, additional configuration may be required.

The selected driver determines the network behavior and available options.

#### Configuring a Network Subnet

Docker allows administrators to specify an IP address range for a network.

Example:

```bash
docker network create \
    --driver bridge \
    --subnet=172.20.0.0/16 \
    custom-network
```

The subnet defines the available IPv4 address range.

You can also specify an IP address range for container allocation:

```bash
docker network create \
    --driver bridge \
    --subnet=172.20.0.0/16 \
    --ip-range=172.20.10.0/24 \
    custom-network
```

Here:

- `--subnet` defines the complete network.
- `--ip-range` defines the range Docker should use for dynamically assigned container addresses.

Specify a gateway:

```bash
docker network create \
    --driver bridge \
    --subnet=172.21.0.0/16 \
    --gateway=172.21.0.1 \
    custom-network
```

You can also define an IPv6 subnet when IPv6 is enabled and supported by the Docker daemon:

```bash
docker network create \
    --driver bridge \
    --ipv6 \
    --subnet=2001:db8:1::/64 \
    ipv6-network
```

The IPv6 example uses documentation-only address space and is intended for learning.

**Important:** Before selecting a subnet, inspect the host's existing routes and network ranges:

```bash
ip route
```

Avoid overlapping Docker subnets with:

- Host networks.
- VPN networks.
- Corporate networks.
- Cloud networks.
- Other Docker networks.

Overlapping subnets can cause routing conflicts and connectivity failures.

#### Configuring Network Options

Docker supports additional network options depending on the selected driver.

For bridge networks, options may include:

- Bridge interface name.
- Gateway mode.
- Inter-container communication behavior.
- Network isolation behavior.
- IP masquerading.
- Host binding address.

Example:

```bash
docker network create \
    --driver bridge \
    --opt com.docker.network.bridge.name=br-app \
    custom-bridge
```

Inspect the resulting network:

```bash
docker network inspect custom-bridge
```

The bridge interface may appear on the host as:

```bash
ip link show br-app
```

Driver-specific options should be checked against the Docker documentation because not all options apply to every network driver.

#### Connecting a Container to a Network

You can attach a container to a network when creating it:

```bash
docker run -d \
    --name web \
    --network app-network \
    nginx
```

You can also connect an existing container to another network.

Syntax:

```bash
docker network connect NETWORK_NAME CONTAINER_NAME
```

Example:

```bash
docker network connect app-network web
```

Inspect the container:

```bash
docker inspect web
```

A container can be attached to multiple networks simultaneously.

This is useful when an application needs access to different network segments.

#### Connecting a Container to Multiple Networks

Consider an application that needs access to both frontend and backend networks.

Create the networks:

```bash
docker network create frontend
docker network create backend
```

Start the application:

```bash
docker run -d \
    --name app \
    --network frontend \
    nginx
```

Connect it to the backend network:

```bash
docker network connect backend app
```

Inspect its network configuration:

```bash
docker inspect app
```

The application now has connectivity through both networks.

A simplified architecture:

```text
+--------------------+      +--------------------+
|  Frontend Network  |      |  Backend Network   |
|                    |      |                    |
|  +--------------+  |      |  +--------------+  |
|  | Web Server   |--+------|--| Application  |  |
|  +--------------+  |      |  +--------------+  |
|                    |      |         |          |
+--------------------+      |  +--------------+  |
                            |  | Database     |  |
                            |  +--------------+  |
                            +--------------------+
```

The application container acts as a member of both networks.

However, attaching a container to multiple networks does not automatically make it a router or firewall between them. Routing and forwarding behavior must be configured separately when required.

#### Disconnecting a Container from a Network

Use `docker network disconnect` to detach a container from a network.

Syntax:

```bash
docker network disconnect NETWORK_NAME CONTAINER_NAME
```

Example:

```bash
docker network disconnect backend app
```

Verify the network configuration:

```bash
docker inspect app
```

The container remains connected to its other networks.

A container cannot normally be disconnected from its only network through this operation while remaining in a valid network configuration.

#### Inspecting Docker Networks

Use:

```bash
docker network inspect NETWORK_NAME
```

Example:

```bash
docker network inspect app-network
```

The output contains information such as:

- Network ID.
- Network name.
- Driver.
- Scope.
- IPAM configuration.
- Subnet.
- Gateway.
- Connected containers.
- Network options.

Display only the driver:

```bash
docker network inspect \
    --format '{{.Driver}}' \
    app-network
```

Display the subnet:

```bash
docker network inspect \
    --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}' \
    app-network
```

Display the gateway:

```bash
docker network inspect \
    --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}' \
    app-network
```

List the connected container names:

```bash
docker network inspect \
    --format '{{range $id, $container := .Containers}}{{$container.Name}}{{"\n"}}{{end}}' \
    app-network
```

These commands are useful for network troubleshooting and administration.

#### Assigning a Static Container IP Address

Docker can assign a specific IP address to a container on a user-defined network.

First, create a network with a defined subnet:

```bash
docker network create \
    --subnet=172.25.0.0/16 \
    static-network
```

Run a container with a specified IP address:

```bash
docker run -d \
    --name static-web \
    --network static-network \
    --ip 172.25.0.10 \
    nginx
```

Inspect the assigned address:

```bash
docker inspect \
    --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
    static-web
```

The address must:

- Belong to the network subnet.
- Be available for assignment.
- Not conflict with another endpoint.
- Not be reserved for the gateway or another network component.

Static container IP addresses can be useful for specialized integrations, but service names and DNS-based discovery are generally more flexible.

#### Managing Network Aliases

A network alias provides an additional DNS name for a container on a particular network.

Example:

```bash
docker run -d \
    --name database \
    --network app-network \
    --network-alias db \
    mysql:8.0
```

Other containers on the same user-defined network can resolve the alias:

```bash
getent hosts db
```

You can also assign aliases when connecting an existing container:

```bash
docker network connect \
    --alias database-service \
    app-network \
    database
```

Network aliases are useful when applications need stable service names that are independent of container names.

When multiple containers share the same alias, DNS may return multiple addresses. Applications should not assume an alias always resolves to exactly one endpoint.

#### Removing Docker Networks

Use `docker network rm` to remove a network.

Syntax:

```bash
docker network rm NETWORK_NAME
```

Example:

```bash
docker network rm app-network
```

Docker normally refuses to remove a network while containers remain connected to it.

Inspect the network first:

```bash
docker network inspect app-network
```

Disconnect or remove its containers:

```bash
docker network disconnect app-network web
```

Then remove the network:

```bash
docker network rm app-network
```

You can remove multiple networks:

```bash
docker network rm frontend backend
```

#### Removing Unused Networks

Docker provides a cleanup command for unused networks:

```bash
docker network prune
```

Docker asks for confirmation before removing eligible unused networks.

Skip confirmation:

```bash
docker network prune -f
```

You can filter networks by age or labels when supported by the Docker command and version.

Before pruning, inspect existing networks:

```bash
docker network ls
```

**Important:** Removing an unused network can affect workflows that expect that network to exist for future containers. Verify the network's purpose before cleanup.

#### Understanding Network Management Best Practices

Follow these practices:

1. Prefer user-defined bridge networks over the default bridge for application deployments.
2. Use meaningful network names.
3. Separate frontend, backend, and database networks when appropriate.
4. Use Docker DNS names instead of hardcoding dynamic container IP addresses.
5. Avoid overlapping Docker subnets and existing network ranges.
6. Attach containers only to networks they require.
7. Inspect network membership when troubleshooting.
8. Use static IP addresses only when there is a clear requirement.
9. Review network aliases for naming conflicts.
10. Avoid connecting unrelated workloads to the same network.
11. Configure external access deliberately.
12. Monitor network changes and remove unused networks carefully.

### Publishing Container Ports

#### Understanding Container Ports

A container can run a network service that listens on an internal port.

For example, an Nginx container normally listens on TCP port `80`.

However, an internal container port is not automatically accessible through the Docker host's network interfaces.

Docker uses port publishing to make a container service accessible through a host IP address and port.

For example:

```bash
docker run -d \
    --name web \
    -p 8080:80 \
    nginx
```

This publishes:

```text
Host Port:      8080
Container Port: 80
Protocol:       TCP
```

The request path is conceptually:

```text
Client
  |
  | HTTP Request
  v
Docker Host :8080
  |
  | Port Publishing
  v
Container :80
  |
  v
Nginx
```

The container continues listening on port `80`, while users access the application through the host's port `8080`.

#### Understanding Port Publishing Syntax

Docker supports several forms of the `-p` and `--publish` options.

General syntax:

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d \
    --name web \
    -p 8080:80 \
    nginx
```

You can also specify the protocol:

```bash
docker run -d \
    --name web \
    -p 8080:80/tcp \
    nginx
```

Docker supports both TCP and UDP port publishing when required.

Example for UDP:

```bash
docker run -d \
    --name dns-test \
    -p 5353:53/udp \
    some-dns-image
```

The image must actually run a UDP service on the specified container port.

#### Publishing Multiple Ports

A container can publish multiple ports.

Example:

```bash
docker run -d \
    --name app \
    -p 8080:80 \
    -p 8443:443 \
    nginx
```

The mappings are:

| Host Port | Container Port | Protocol |
|---|---|---|
| 8080 | 80 | TCP |
| 8443 | 443 | TCP |

The application can be accessed through:

```text
http://localhost:8080
https://localhost:8443
```

The HTTPS endpoint requires the application to be configured with a valid TLS service and certificates.

#### Binding Published Ports to a Specific IP Address

By default, publishing a port without a specific host IP generally makes it available on all host IPv4 interfaces and may also involve IPv6 behavior depending on the daemon configuration.

You can bind a published port to a specific host IP address.

Syntax:

```bash
docker run -p HOST_IP:HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d \
    --name web \
    -p 127.0.0.1:8080:80 \
    nginx
```

The application is available through the host's loopback interface:

```bash
curl http://127.0.0.1:8080
```

It is not intended to be exposed through the host's other network interfaces.

This is useful for local development or services accessed through a local reverse proxy.

To bind to a specific host interface:

```bash
docker run -d \
    --name web \
    -p 192.0.2.10:8080:80 \
    nginx
```

The host must actually have the specified IP address configured.

#### Publishing Ports on All Interfaces

Example:

```bash
docker run -d \
    --name public-web \
    -p 8080:80 \
    nginx
```

This generally publishes the port on all host IPv4 interfaces.

Depending on Docker's configuration and the host networking environment, IPv6 exposure may also be relevant.

Inspect the published port configuration:

```bash
docker port public-web
```

Example output:

```text
80/tcp -> 0.0.0.0:8080
```

The address `0.0.0.0` represents all local IPv4 interfaces.

Publishing a port on all interfaces can expose the service to other systems that can reach the host, subject to firewall rules and network configuration.

**Security warning:** Do not assume that a service is private simply because it runs inside a container. Published ports may expose it to external networks.

#### Understanding the Difference Between EXPOSE and -p

Docker provides two related but different concepts:

- `EXPOSE` in a Dockerfile.
- `-p` or `--publish` when running a container.

The `EXPOSE` instruction documents the port that an application is expected to use.

Example Dockerfile:

```dockerfile
FROM nginx:alpine

EXPOSE 80
```

Build the image:

```bash
docker build -t custom-nginx .
```

The `EXPOSE` instruction does not automatically publish the port on the host.

You still need to publish it when creating the container:

```bash
docker run -d \
    --name custom-web \
    -p 8080:80 \
    custom-nginx
```

You can also use:

```bash
docker run -d \
    --name custom-web \
    -P \
    custom-nginx
```

The uppercase `-P` publishes ports declared through `EXPOSE` to dynamically assigned host ports.

Inspect the result:

```bash
docker port custom-web
```

The key difference is:

| Feature | EXPOSE | -p / --publish |
|---|---|---|
| Declares application port | Yes | No |
| Publishes a host port | No | Yes |
| Used in Dockerfile | Yes | No |
| Used during container creation | No | Yes |
| Automatically makes a service externally accessible | No | Yes, subject to network and firewall configuration |

#### Publishing a Range of Ports

Docker can publish a range of ports.

Example:

```bash
docker run -d \
    --name port-range \
    -p 8000-8010:8000-8010/tcp \
    my-app
```

The container image must run services on the corresponding container ports.

You can also publish a container port range to dynamically assigned host ports:

```bash
docker run -d \
    --name dynamic-ports \
    -p 8000-8010 \
    my-app
```

The host ports are selected from available ports in the configured ephemeral port range.

Inspect the assigned mappings:

```bash
docker port dynamic-ports
```

#### Understanding Dynamic Host Port Assignment

Docker can select an available host port automatically.

For example:

```bash
docker run -d \
    --name dynamic-web \
    -p 80 \
    nginx
```

Docker publishes container port `80` using an automatically selected host port.

Check the mapping:

```bash
docker port dynamic-web
```

Example output:

```text
80/tcp -> 0.0.0.0:32768
```

The selected port is illustrative. Your host may receive a different port.

Dynamic publishing is useful when:

- Running multiple test containers.
- Avoiding fixed host port conflicts.
- Creating temporary development environments.
- Running automated tests.

#### Understanding Port Publishing and Firewall Rules

Docker uses host networking facilities to implement port publishing.

Depending on the environment, it may configure:

- NAT rules.
- Firewall rules.
- Packet forwarding.
- Proxy processes.
- Network address translation.

On Linux, Docker commonly integrates with the host's firewall infrastructure.

Inspect the firewall ruleset where appropriate:

```bash
sudo nft list ruleset
```

If the system uses iptables-compatible rules:

```bash
sudo iptables -t nat -L -n -v
```

Docker's networking behavior depends on the firewall backend, daemon configuration, and operating system.

**Important:** Do not manually modify Docker-managed firewall rules unless you understand the consequences. Incorrect firewall changes can break published ports or expose services unintentionally.

Also, do not assume that UFW or another firewall frontend always controls Docker-published traffic in the way expected. Review Docker's firewall integration and the host's actual packet-filtering configuration.

#### Checking Published Ports

Use `docker port` to inspect a container's published ports.

Syntax:

```bash
docker port CONTAINER_NAME
```

Example:

```bash
docker port web
```

Display a specific container port:

```bash
docker port web 80
```

You can also inspect port bindings:

```bash
docker inspect \
    --format '{{json .NetworkSettings.Ports}}' \
    web
```

Check listening host ports:

```bash
sudo ss -lntup
```

Depending on Docker's networking implementation, published ports may be implemented entirely through kernel packet-filtering rules without a conventional user-space listening socket. Therefore, the absence of a visible process in `ss` does not always mean that port publishing is not configured.

#### Understanding Port Conflicts

Two containers cannot normally claim the same host IP address, protocol, and port combination simultaneously.

For example:

```bash
docker run -d \
    --name web-one \
    -p 8080:80 \
    nginx
```

Attempting the same mapping for another container:

```bash
docker run -d \
    --name web-two \
    -p 8080:80 \
    nginx
```

may fail because the host port is already allocated.

Use a different host port:

```bash
docker run -d \
    --name web-two \
    -p 8081:80 \
    nginx
```

Now the applications can be accessed through:

```text
http://localhost:8080
http://localhost:8081
```

Alternatively, bind services to different specific host IP addresses when the host has multiple interfaces and the configuration allows it.

#### Understanding Internal Communication Without Published Ports

Containers connected to the same user-defined bridge network can communicate using their container ports without publishing those ports on the host.

Example:

```bash
docker network create app-network
```

Start a database container:

```bash
docker run -d \
    --name database \
    --network app-network \
    mysql:8.0
```

Start an application container:

```bash
docker run -d \
    --name app \
    --network app-network \
    ubuntu:24.04 \
    sleep infinity
```

The application can connect to the database using:

```text
database:3306
```

No host port publishing is required for communication between these containers.

This is an important security and architecture principle:

**Publish only the ports that must be accessible outside the Docker network.**

#### Understanding Port Publishing Best Practices

Follow these practices:

1. Publish only ports that applications actually need.
2. Bind development services to `127.0.0.1` when external access is unnecessary.
3. Avoid publishing database ports directly to untrusted networks.
4. Use separate host ports when running multiple instances.
5. Use TCP or UDP explicitly when clarity is important.
6. Inspect published ports after container creation.
7. Review firewall rules and network exposure.
8. Use reverse proxies for controlled application access.
9. Do not confuse `EXPOSE` with actual host port publishing.
10. Avoid exposing administrative interfaces unnecessarily.

### Inspecting Container Network Connectivity

#### Inspecting Container Network Configuration

Docker provides several commands for inspecting container network configuration.

The most comprehensive command is:

```bash
docker inspect CONTAINER_NAME
```

Example:

```bash
docker inspect web
```

The network configuration is available under:

```text
NetworkSettings
```

You can display the network settings:

```bash
docker inspect \
    --format '{{json .NetworkSettings}}' \
    web
```

Display the container's IP address:

```bash
docker inspect \
    --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
    web
```

Display its gateway:

```bash
docker inspect \
    --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}' \
    web
```

Display the MAC address:

```bash
docker inspect \
    --format '{{range .NetworkSettings.Networks}}{{.MacAddress}}{{end}}' \
    web
```

These commands help identify the container's network configuration without manually inspecting the complete JSON output.

#### Inspecting Network Interfaces Inside Containers

You can inspect a container's network interfaces using standard Linux networking tools.

Example:

```bash
docker exec web ip addr
```

Display routing information:

```bash
docker exec web ip route
```

Inspect the ARP or neighbor table:

```bash
docker exec web ip neigh
```

Some minimal images do not include the `ip` utility.

In such cases, use an appropriate diagnostic image or install the necessary tools when permitted.

For example, create a temporary Ubuntu container:

```bash
docker run --rm \
    --network container:web \
    ubuntu:24.04 \
    bash -c 'apt-get update && apt-get install -y iproute2 iputils-ping'
```

The `--network container:web` option shares the target container's network namespace.

This approach is useful for diagnosing network issues without permanently changing the application image.

**Important:** A diagnostic container using another container's network namespace shares its network environment. It should be used only when that access is appropriate.

#### Testing Connectivity Between Containers

Containers connected to the same user-defined bridge network can communicate through their network names.

Create a network:

```bash
docker network create test-network
```

Run a web server:

```bash
docker run -d \
    --name web \
    --network test-network \
    nginx
```

Run a diagnostic container:

```bash
docker run -d \
    --name client \
    --network test-network \
    ubuntu:24.04 \
    sleep infinity
```

Install connectivity tools:

```bash
docker exec client apt-get update
docker exec client apt-get install -y curl iputils-ping
```

Resolve the web container:

```bash
docker exec client getent hosts web
```

Test ICMP connectivity:

```bash
docker exec client ping -c 4 web
```

Test HTTP connectivity:

```bash
docker exec client curl -I http://web
```

If the connection succeeds, the client container can communicate with the web container.

Remember that a successful DNS lookup does not prove the application is available, and a failed ping does not necessarily mean TCP or HTTP connectivity is unavailable.

#### Testing Container-to-Host Connectivity

Containers may need to access services running on the Docker host.

The correct method depends on the network driver and host configuration.

For example, a Linux container connected to the default bridge can often reach the host through the bridge gateway address.

Inspect the container's default route:

```bash
docker exec client ip route
```

Example output:

```text
default via 172.17.0.1 dev eth0
```

In this example, `172.17.0.1` is the gateway address for the container's network.

Test connectivity to it:

```bash
docker exec client ping -c 4 172.17.0.1
```

The host service must also listen on an address reachable from the container.

A service listening only on:

```text
127.0.0.1
```

is normally accessible only through the host's loopback interface, not through the bridge gateway.

On Docker Desktop, special host-access mechanisms may be available, such as:

```text
host.docker.internal
```

Support and behavior depend on the Docker platform and configuration.

#### Understanding Container DNS Troubleshooting

DNS problems can prevent containers from communicating through service names.

Start by inspecting the resolver configuration:

```bash
docker exec client cat /etc/resolv.conf
```

Test name resolution:

```bash
docker exec client getent hosts web
```

If available, use `nslookup`:

```bash
docker exec client nslookup web
```

Check that both containers are attached to the same user-defined network:

```bash
docker network inspect test-network
```

Common DNS problems include:

- Containers connected to different networks.
- Incorrect container names or aliases.
- Containers no longer running.
- Missing DNS utilities.
- Incorrect custom DNS configuration.
- Network configuration problems.
- Application-level DNS caching.

For external DNS issues, test a known domain separately:

```bash
docker exec client getent hosts example.com
```

This helps distinguish internal Docker service discovery problems from external DNS resolution problems.

#### Inspecting Container Network Membership

Use:

```bash
docker network inspect NETWORK_NAME
```

For example:

```bash
docker network inspect test-network
```

The output includes the containers connected to the network.

You can also inspect a specific container:

```bash
docker inspect client
```

Display its connected network names:

```bash
docker inspect \
    --format '{{range $name, $network := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}' \
    client
```

This is useful when a container unexpectedly cannot reach another service.

#### Monitoring Container Network Statistics

Docker provides the `stats` command for monitoring container resource usage.

Run:

```bash
docker stats
```

Display statistics for a specific container:

```bash
docker stats web
```

The output may include:

- CPU usage.
- Memory usage.
- Network input/output.
- Block input/output.
- Process count.

Example:

```text
CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT   NET I/O
a1b2c3d4e5f6   web    0.20%   25MiB / 2GiB        1.2MB / 900kB
```

The values are illustrative.

Use a non-streaming report:

```bash
docker stats --no-stream
```

Display statistics for selected containers:

```bash
docker stats web client
```

Network I/O statistics help identify unusually high traffic or unexpected data transfer.

However, these counters alone do not identify the cause of network traffic.

#### Inspecting Network Traffic on the Docker Host

Docker container traffic can be inspected using host networking tools.

List host interfaces:

```bash
ip link show
```

Inspect Docker bridge interfaces:

```bash
ip addr show docker0
```

Inspect network routes:

```bash
ip route
```

Inspect listening sockets:

```bash
sudo ss -tulnp
```

Inspect traffic on a Docker bridge:

```bash
sudo tcpdump -i docker0
```

Capture traffic for a specific port:

```bash
sudo tcpdump -i docker0 'tcp port 80'
```

The Docker bridge name may differ for user-defined networks.

Find bridge-related interfaces:

```bash
ip -br link
```

You can also inspect the network:

```bash
docker network inspect app-network
```

This helps identify the network configuration and associated bridge interface.

**Important:** Packet capture may expose application data, credentials, and other sensitive information. Capture only traffic you own or are explicitly authorized to inspect.

#### Understanding Network Connectivity Problems

Common Docker networking problems include:

| Problem | Possible Cause | Diagnostic Approach |
|---|---|---|
| Container cannot reach another container | Different networks or incorrect DNS name. | Inspect network membership and DNS resolution. |
| Container cannot access the internet | Routing, DNS, NAT, or firewall problem. | Inspect routes, resolver configuration, and host networking. |
| Published port is inaccessible | Incorrect mapping or firewall restriction. | Check `docker port`, application listeners, and firewall rules. |
| Port publishing fails | Host port already in use. | Inspect existing containers and host sockets. |
| Container cannot reach host service | Host service bound only to loopback. | Inspect host listening addresses and container routes. |
| DNS name cannot be resolved | Incorrect network membership or DNS configuration. | Use `getent hosts` and inspect the network. |
| Container has no network interface | `none` network or unusual configuration. | Inspect network mode and interfaces. |
| External clients cannot reach the container | Host binding, firewall, routing, or upstream restrictions. | Inspect published ports and network policies. |

#### Using a Diagnostic Container

A diagnostic container can provide network tools without installing them into the application container.

For example, use a temporary image containing network utilities:

```bash
docker run --rm \
    --network app-network \
    nicolaka/netshoot \
    ip addr
```

Inspect routes:

```bash
docker run --rm \
    --network app-network \
    nicolaka/netshoot \
    ip route
```

Test DNS:

```bash
docker run --rm \
    --network app-network \
    nicolaka/netshoot \
    nslookup web
```

Test connectivity:

```bash
docker run --rm \
    --network app-network \
    nicolaka/netshoot \
    curl -I http://web
```

The `nicolaka/netshoot` image is a third-party diagnostic image that includes numerous networking utilities.

For environments with strict security requirements, review the image source and use a trusted, approved diagnostic image.

#### Troubleshooting a Docker Network Step by Step

When a container cannot communicate with another service, follow a systematic troubleshooting process.

**Step 1: Verify Container Status**

```bash
docker ps -a
```

Make sure both containers are running.

**Step 2: Inspect Network Membership**

```bash
docker network inspect app-network
```

Confirm that both containers belong to the intended network.

**Step 3: Inspect Container IP Configuration**

```bash
docker inspect web
```

Check the assigned IP address and network configuration.

**Step 4: Test DNS Resolution**

```bash
docker exec client getent hosts web
```

Verify that the target container name resolves.

**Step 5: Test Basic Connectivity**

```bash
docker exec client ping -c 4 web
```

Remember that ICMP may be blocked even when application traffic works.

**Step 6: Test the Application Port**

```bash
docker exec client curl -v http://web:80
```

This checks application-level connectivity.

**Step 7: Inspect the Application Listener**

```bash
docker exec web ss -lntp
```

Verify that the application is listening on the expected port.

The `ss` utility may need to be installed in the container.

**Step 8: Inspect Host Network Configuration**

```bash
ip addr
ip route
```

Check host interfaces and routes.

**Step 9: Inspect Firewall Configuration**

```bash
sudo nft list ruleset
```

If the host uses another firewall backend, inspect the corresponding configuration.

**Step 10: Review Docker Network Logs and Configuration**

Inspect the Docker daemon and network configuration when necessary:

```bash
docker info
```

On systemd-based Linux systems, inspect Docker daemon logs:

```bash
sudo journalctl -u docker
```

This process helps isolate whether the problem originates from the application, container configuration, DNS, Docker network, host networking, or firewall.

#### Docker Networking Best Practices

Follow these practices when designing and managing container networks:

1. Use user-defined bridge networks for related containers.
2. Prefer container names and network aliases over hardcoded IP addresses.
3. Separate application tiers when appropriate.
4. Publish only ports that need external access.
5. Bind development services to loopback when possible.
6. Avoid exposing database ports unnecessarily.
7. Use meaningful network names and address ranges.
8. Avoid overlapping Docker subnets with existing networks.
9. Inspect container network membership during troubleshooting.
10. Use host networking only when its reduced isolation is justified.
11. Configure overlay networking carefully in multi-host environments.
12. Monitor network traffic and resource consumption.
13. Review firewall and routing rules after network changes.
14. Use diagnostic containers when application images lack network tools.
15. Capture network traffic only with proper authorization.
16. Keep Docker Engine and networking components updated.
17. Document network architecture and port mappings.
18. Avoid unnecessary network connections between unrelated workloads.

#### Common Docker Networking Commands

| Command | Description |
|---|---|
| `docker network ls` | List Docker networks. |
| `docker network create NAME` | Create a Docker network. |
| `docker network inspect NAME` | Inspect a network. |
| `docker network connect NETWORK CONTAINER` | Connect a container to a network. |
| `docker network disconnect NETWORK CONTAINER` | Disconnect a container from a network. |
| `docker network rm NAME` | Remove a network. |
| `docker network prune` | Remove unused networks. |
| `docker port CONTAINER` | Display published port mappings. |
| `docker inspect CONTAINER` | Inspect container configuration. |
| `docker stats` | Monitor container resource usage. |
| `docker exec CONTAINER ip addr` | Inspect container IP configuration. |
| `docker exec CONTAINER ip route` | Inspect container routes. |
| `docker exec CONTAINER getent hosts NAME` | Test name resolution. |
| `docker exec CONTAINER ping HOST` | Test ICMP connectivity. |
| `docker exec CONTAINER curl URL` | Test application connectivity. |

#### Summary

Docker Networking provides the connectivity and isolation required for containerized applications.

Network namespaces give containers independent network environments, while virtual Ethernet interfaces and bridge networks connect containers to each other and to external systems.

Docker supports several network drivers, including bridge, host, none, overlay, macvlan, and ipvlan. Each driver serves different networking requirements.

User-defined bridge networks are generally the preferred option for communication between containers on a single Docker host because they provide automatic DNS-based service discovery.

Port publishing makes container services accessible through host network addresses and ports. However, internal container communication does not require publishing ports, and unnecessary port exposure should be avoided.

By understanding network drivers, managing Docker networks, inspecting connectivity, and troubleshooting DNS, routing, and firewall issues, administrators can build secure and reliable container networking environments.

**Additional Resources:**

- Docker Networking Documentation: https://docs.docker.com/engine/network/
- Docker Network Drivers: https://docs.docker.com/engine/network/drivers/
- Bridge Networks: https://docs.docker.com/engine/network/drivers/bridge/
- Host Networking: https://docs.docker.com/engine/network/drivers/host/
- Overlay Networks: https://docs.docker.com/engine/network/drivers/overlay/
- Macvlan Networks: https://docs.docker.com/engine/network/drivers/macvlan/
- IPvlan Networks: https://docs.docker.com/engine/network/drivers/ipvlan/
- Port Publishing: https://docs.docker.com/engine/network/port-publishing/
- Docker Network CLI Reference: https://docs.docker.com/reference/cli/docker/network/

---


## Container Runtime and Standards

Container runtimes are responsible for creating, configuring, starting, and managing containers.

Although Docker provides a convenient interface for working with containers, the actual execution process involves multiple components working together.

These components handle image management, container lifecycle operations, filesystem configuration, namespaces, cgroups, security restrictions, and process execution.

Understanding container runtimes and industry standards helps administrators understand how containers work internally and how different container platforms interact with the same underlying technologies.

### Understanding Container Runtimes

#### Understanding Container Runtimes

A container runtime is a software component responsible for running and managing containers.

It provides the functionality required to transform a container image into a running process with an isolated execution environment.

A container runtime typically handles tasks such as:

- Preparing the container filesystem.
- Configuring namespaces.
- Applying resource limits through cgroups.
- Configuring capabilities and security restrictions.
- Setting environment variables.
- Configuring the container's working directory.
- Preparing network interfaces and mounts.
- Starting the container process.
- Managing the container's execution lifecycle.
- Cleaning up resources after termination.

Container runtimes are essential components of modern container platforms.

Examples include:

| Runtime | Description |
|---|---|
| runc | A low-level OCI-compliant runtime used to create and execute containers. |
| containerd | A container runtime daemon that manages container lifecycle operations and image handling. |
| CRI-O | A container runtime implementation designed for Kubernetes environments. |
| crun | A lightweight OCI-compliant runtime implemented in C. |
| Kata Containers | Provides container experiences using lightweight virtual machines for stronger workload isolation. |
| gVisor | Provides an application kernel layer that intercepts and handles many system calls. |

Not all these components operate at the same architectural level.

For example, `containerd` is a higher-level container runtime that manages container lifecycle operations, while `runc` is a low-level runtime responsible for creating and starting containers according to OCI specifications.

#### Understanding High-Level and Low-Level Runtimes

Container runtime architectures commonly distinguish between high-level and low-level runtimes.

**High-Level Container Runtimes**

High-level runtimes manage container lifecycle operations and coordinate lower-level components.

Their responsibilities may include:

- Managing container images.
- Managing container metadata.
- Coordinating container creation.
- Managing snapshots and filesystem layers.
- Managing container execution requests.
- Monitoring container processes.
- Coordinating container lifecycle events.

Examples include:

- containerd
- CRI-O

**Low-Level Container Runtimes**

Low-level runtimes handle the actual creation and execution of containers.

Their responsibilities commonly include:

- Creating container namespaces.
- Configuring cgroups.
- Applying Linux capabilities.
- Configuring mount namespaces.
- Applying security profiles.
- Setting up the container process.
- Executing the requested application.

Examples include:

- runc
- crun

A simplified architecture looks like this:

```text
+-----------------------------+
|       Container Platform    |
|                             |
|          Docker CLI         |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Docker Engine        |
|                             |
|        dockerd              |
+--------------+--------------+
               |
               v
+-----------------------------+
|          containerd         |
|                             |
|   Image and Container       |
|   Lifecycle Management      |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Low-Level Runtime    |
|                             |
|           runc              |
+--------------+--------------+
               |
               v
+-----------------------------+
|       Linux Kernel          |
|                             |
| Namespaces | cgroups        |
| Capabilities | Seccomp      |
| Filesystems | Networking    |
+-----------------------------+
```

This is a simplified representation of a common Docker Engine architecture. Actual implementations may include additional components, such as containerd shims, snapshotters, networking components, and runtime plugins.

#### Understanding the Linux Kernel's Role

Containers are not independent operating systems.

They are isolated processes running on the host kernel.

The Linux kernel provides the fundamental mechanisms used to implement container isolation and resource management.

Important kernel features include:

**Namespaces**

Namespaces isolate different types of system resources.

Common Linux namespaces include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process ID visibility. |
| NET | Isolates network interfaces, routes, and network-related state. |
| MNT | Isolates mount points and filesystem mount views. |
| UTS | Isolates hostname and domain name information. |
| IPC | Isolates inter-process communication resources. |
| USER | Isolates user and group ID mappings. |
| CGROUP | Isolates the visibility of cgroup hierarchies. |
| TIME | Isolates certain system clock views. |

**Control Groups (cgroups)**

Control groups manage and account for resource consumption.

They can control or monitor resources such as:

- CPU usage.
- Memory consumption.
- Block I/O.
- Process counts.
- Other supported kernel resources.

**Linux Capabilities**

Capabilities divide traditional root privileges into smaller permissions.

A container can receive only the capabilities required by its workload.

**Seccomp**

Seccomp restricts the system calls available to a process.

**AppArmor and SELinux**

These security systems can enforce additional access-control restrictions on container processes.

Together, these kernel features provide the foundation for container isolation.

#### Understanding Container Runtime Responsibilities

A runtime must prepare several components before a container can execute its application.

A typical container creation process involves:

1. Receiving a container creation request.
2. Preparing the container's root filesystem.
3. Creating or configuring namespaces.
4. Configuring resource limits.
5. Setting up mounts.
6. Applying security restrictions.
7. Configuring environment variables.
8. Preparing the container process.
9. Starting the application.
10. Monitoring execution and handling termination.

For example, consider:

```bash
docker run -d \
    --name web \
    --memory=512m \
    --cpus=1 \
    nginx
```

Docker coordinates the required components to create and execute the container.

The container runtime helps ensure that:

- The container has an isolated execution environment.
- Memory consumption is subject to the configured limit.
- CPU usage is constrained according to the configured quota.
- The requested application is started.
- The container's lifecycle can be monitored.

The exact implementation depends on the Docker Engine configuration and runtime version.

#### Understanding Runtime and Container Images

A container image is not itself a running container.

An image provides the filesystem content and metadata required to create a container.

A runtime uses this information to prepare an executable environment.

For example:

```bash
docker pull nginx
```

Downloads the image.

Then:

```bash
docker create --name web nginx
```

Creates a container without starting it.

Finally:

```bash
docker start web
```

Starts the container.

These operations demonstrate the difference between image management, container creation, and process execution.

The image supplies the application filesystem and configuration, while the runtime infrastructure prepares the environment in which the application runs.

#### Understanding Runtime Interfaces

Different container platforms use interfaces to communicate with runtime components.

Important interfaces and specifications include:

- OCI Runtime Specification.
- OCI Image Specification.
- OCI Distribution Specification.
- Container Runtime Interface (CRI).

The Open Container Initiative defines standards for container images, runtimes, and image distribution.

The Kubernetes Container Runtime Interface defines how Kubernetes communicates with container runtimes.

These interfaces help different container platforms and implementations work together without requiring every component to use the same internal architecture.

### Understanding containerd and runc

#### Understanding containerd

`containerd` is an open-source container runtime daemon responsible for managing container lifecycle operations and related container resources.

It is widely used as a core component in modern container platforms.

Docker Engine uses containerd to coordinate many operations involved in creating and managing containers.

containerd provides functionality such as:

- Image transfer and management.
- Image unpacking.
- Snapshot management.
- Container metadata management.
- Container lifecycle coordination.
- Runtime integration.
- Container process monitoring.
- Container event management.

It is designed to provide core container functionality while allowing higher-level platforms to build additional features around it.

Official project:

https://containerd.io/

#### Understanding containerd Architecture

A simplified containerd architecture looks like this:

```text
+----------------------------+
|       Docker Engine        |
|                            |
|         dockerd            |
+-------------+--------------+
              |
              v
+----------------------------+
|         containerd         |
|                            |
|   Image Management         |
|   Snapshot Management      |
|   Container Management    |
|   Runtime Coordination    |
+-------------+--------------+
              |
              v
+----------------------------+
|      containerd-shim       |
|                            |
|   Container Process        |
|   Lifecycle Management     |
+-------------+--------------+
              |
              v
+----------------------------+
|            runc            |
|                            |
|   Container Initialization|
|   Namespace Configuration |
|   cgroup Configuration    |
|   Process Execution       |
+-------------+--------------+
              |
              v
+----------------------------+
|         Linux Kernel       |
+----------------------------+
```

This diagram illustrates a common execution path. The exact process and component arrangement can vary with containerd, runtime, and Docker Engine versions.

#### Understanding the containerd Daemon

The containerd daemon provides the main service for container lifecycle management.

On many Linux systems, it runs as a background service.

Check its status:

```bash
sudo systemctl status containerd
```

Start it:

```bash
sudo systemctl start containerd
```

Stop it:

```bash
sudo systemctl stop containerd
```

Enable it at startup:

```bash
sudo systemctl enable containerd
```

Check the installed version:

```bash
containerd --version
```

Check available command-line options:

```bash
containerd --help
```

Inspect its configuration:

```bash
sudo containerd config dump
```

The common configuration file is:

```text
/etc/containerd/config.toml
```

However, the configuration file may not exist until it is generated or initialized.

Generate a default configuration:

```bash
sudo mkdir -p /etc/containerd

containerd config default | \
    sudo tee /etc/containerd/config.toml
```

Restart the service after making configuration changes:

```bash
sudo systemctl restart containerd
```

**Important:** Changing containerd configuration can affect Docker and other services that depend on it. Review configuration changes before applying them, especially on production systems.

#### Understanding containerd Namespaces

containerd provides its own namespace mechanism for organizing containerd resources.

These namespaces are different from Linux kernel namespaces.

containerd namespaces logically separate resources such as:

- Containers.
- Images.
- Snapshots.
- Related metadata.

For example, Docker commonly uses the containerd namespace:

```text
moby
```

Kubernetes commonly uses:

```text
k8s.io
```

List containerd namespaces:

```bash
sudo ctr namespaces list
```

Example output:

```text
NAME
default
moby
k8s.io
```

The exact namespaces depend on the installed software and configuration.

List containers in a namespace:

```bash
sudo ctr --namespace moby containers list
```

List images in a namespace:

```bash
sudo ctr --namespace moby images list
```

The `--namespace` option determines which containerd resource namespace is being accessed.

**Important:** Do not confuse containerd namespaces with Linux namespaces.

containerd namespaces organize runtime resources, while Linux namespaces isolate kernel resources for processes.

#### Understanding ctr

`ctr` is a command-line client for interacting directly with containerd.

It is primarily intended for development, debugging, and administrative tasks.

Check its version:

```bash
sudo ctr version
```

Display available commands:

```bash
sudo ctr --help
```

List containerd namespaces:

```bash
sudo ctr namespaces list
```

List images:

```bash
sudo ctr images list
```

List containers:

```bash
sudo ctr containers list
```

List tasks:

```bash
sudo ctr tasks list
```

The distinction between containers and tasks is important:

- A container represents the configured container object.
- A task represents an execution instance associated with a container.

A container can exist without a running task.

#### Working with Images Using ctr

Pull an image:

```bash
sudo ctr images pull docker.io/library/alpine:latest
```

List downloaded images:

```bash
sudo ctr images list
```

Inspect an image:

```bash
sudo ctr images check
```

The exact image management commands and behavior depend on the containerd version.

Unlike Docker CLI, `ctr` is a low-level administrative interface and does not aim to provide the same user-friendly workflow.

#### Creating Containers with ctr

You can create a container directly through containerd.

For example:

```bash
sudo ctr images pull docker.io/library/alpine:latest
```

Create a container:

```bash
sudo ctr run \
    --rm \
    docker.io/library/alpine:latest \
    alpine-test \
    echo "Hello from containerd"
```

This command:

- Uses the Alpine image.
- Creates a container named `alpine-test`.
- Executes the `echo` command.
- Removes the container after execution because of `--rm`.

The command demonstrates direct containerd interaction without using Docker CLI.

**Important:** `ctr` is not a complete replacement for Docker. It is a lower-level client and does not provide all Docker features, such as the familiar Docker network and Compose workflows.

#### Understanding containerd-shim

A containerd shim is an intermediate process that helps manage container execution.

It allows container processes to remain manageable independently of the main containerd daemon process.

Its responsibilities commonly include:

- Managing the container process lifecycle.
- Maintaining the process relationship with containerd.
- Handling process exit notifications.
- Managing standard input and output.
- Supporting container execution after containerd daemon restarts.

A shim helps separate the lifecycle of individual container processes from the lifecycle of the main runtime daemon.

The exact shim implementation depends on the runtime integration.

#### Understanding runc

`runc` is a low-level container runtime that implements the OCI Runtime Specification.

It is responsible for creating and starting containers according to the configuration provided by higher-level components.

It uses Linux kernel features to establish the container execution environment.

Its responsibilities include:

- Creating namespaces.
- Configuring cgroups.
- Setting up mounts.
- Configuring the root filesystem.
- Applying Linux capabilities.
- Applying security settings.
- Configuring the container process.
- Executing the application.

Official project:

https://github.com/opencontainers/runc

#### Understanding runc and OCI Runtime Bundles

The OCI Runtime Specification defines a container bundle.

A runtime bundle generally contains:

```text
container-bundle/
├── config.json
└── rootfs/
    ├── bin/
    ├── etc/
    ├── lib/
    ├── usr/
    └── ...
```

The `config.json` file contains the container runtime configuration.

The `rootfs` directory contains the container's root filesystem.

The runtime uses these components to create and execute the container.

The bundle must follow the OCI Runtime Specification.

#### Understanding runc Commands

Check the installed version:

```bash
runc --version
```

Display available commands:

```bash
runc --help
```

Common commands include:

| Command | Description |
|---|---|
| `runc create` | Creates a container without starting its process. |
| `runc start` | Starts a created container. |
| `runc run` | Creates and starts a container. |
| `runc state` | Displays container state information. |
| `runc list` | Lists containers managed by the runtime. |
| `runc kill` | Sends a signal to a container process. |
| `runc delete` | Deletes a stopped container. |
| `runc exec` | Executes a process inside a running container. |
| `runc pause` | Pauses container processes. |
| `runc resume` | Resumes paused container processes. |

These commands operate on OCI runtime bundles and container IDs rather than Docker image names.

#### Understanding runc Lifecycle Operations

A simplified `runc` workflow involves preparing a bundle and then creating and starting a container.

First, create a bundle directory:

```bash
mkdir -p ~/oci-container/rootfs

cd ~/oci-container
```

Generate a default OCI configuration:

```bash
runc spec
```

This creates:

```text
config.json
```

The generated configuration is a starting point and may require adjustments for the environment.

The root filesystem must also be populated with a suitable Linux filesystem.

For example, an administrator can prepare a root filesystem using an appropriate image extraction or export workflow.

Once the bundle is prepared, a container can be created:

```bash
sudo runc create my-container
```

Inspect its state:

```bash
sudo runc state my-container
```

Start it:

```bash
sudo runc start my-container
```

After the container stops, remove it:

```bash
sudo runc delete my-container
```

**Important:** These commands are illustrative of the OCI runtime workflow. A functional container bundle needs a valid root filesystem and a suitable `config.json`. Running `runc spec` alone does not create a complete, ready-to-run container environment.

#### Understanding the Difference Between containerd and runc

Although containerd and runc are related, they perform different responsibilities.

| Feature | containerd | runc |
|---|---|---|
| Runtime level | Higher-level container runtime | Low-level OCI runtime |
| Image management | Yes | No general image management |
| Snapshot management | Yes | No |
| Container metadata | Yes | Limited to runtime state |
| Lifecycle coordination | Yes | Executes low-level lifecycle operations |
| Namespace configuration | Coordinates runtime configuration | Creates and configures namespaces |
| cgroups | Coordinates resource configuration | Applies runtime cgroup configuration |
| OCI Runtime Specification | Integrates with OCI runtimes | Implements the OCI runtime interface |

A simple way to remember their relationship:

- containerd manages container lifecycle operations.
- runc creates and executes the container process.
- The Linux kernel provides the isolation and resource-control mechanisms.

#### Understanding Docker, containerd, and runc Together

When you execute:

```bash
docker run nginx
```

A simplified sequence is:

1. Docker CLI sends a request to Docker Engine.
2. Docker Engine processes the request.
3. Docker Engine communicates with containerd.
4. containerd ensures the required image is available.
5. containerd prepares the container's filesystem using the configured snapshotter.
6. containerd prepares the container runtime configuration.
7. containerd invokes the configured low-level runtime, commonly runc.
8. runc creates the required isolation environment.
9. The container process starts.
10. containerd and its associated shim coordinate process lifecycle management.

This architecture separates the user-facing Docker interface from lower-level container execution components.

**Important:** Modern Docker installations can use different image stores, snapshotters, and runtime configurations. The sequence above describes a common architecture rather than an invariant implementation for every Docker release.

### Understanding OCI Standards

#### Understanding the Open Container Initiative

The Open Container Initiative (OCI) is an open-source project that defines standards for container technologies.

Its goal is to improve compatibility and interoperability between container platforms and runtime implementations.

Without common standards, different container systems could require completely different image formats and runtime interfaces.

OCI provides specifications that allow tools from different projects to work with compatible container images and execution configurations.

Official website:

https://opencontainers.org/

The main OCI specifications include:

- OCI Image Specification.
- OCI Runtime Specification.
- OCI Distribution Specification.

#### Understanding the OCI Image Specification

The OCI Image Specification defines how container images are structured and represented.

It provides a standardized format for storing:

- Image configuration.
- Filesystem layers.
- Image manifests.
- Image indexes.
- Content descriptors.
- Metadata.

An OCI image is composed of several related components.

A simplified structure:

```text
OCI Image
   |
   +---- Image Index
   |
   +---- Image Manifest
   |        |
   |        +---- Image Configuration
   |        |
   |        +---- Filesystem Layer 1
   |        |
   |        +---- Filesystem Layer 2
   |        |
   |        +---- Filesystem Layer 3
   |
   +---- Content Digests
```

**Image Manifest**

The image manifest describes the image configuration and filesystem layers.

It contains descriptors that identify the associated content.

**Image Configuration**

The image configuration contains information such as:

- Operating system.
- CPU architecture.
- Environment variables.
- Default command.
- Default entrypoint.
- Working directory.
- Image history.
- Root filesystem information.

**Filesystem Layers**

Image layers represent filesystem changes.

Each layer contains content that contributes to the final container filesystem.

Container image layers are generally distributed and stored using content-addressable identifiers.

**Image Index**

An image index can reference multiple image manifests.

This is commonly used for multi-platform images.

For example, one image tag may provide variants for:

- Linux AMD64.
- Linux ARM64.
- Other supported operating systems and architectures.

When pulling a multi-platform image, the image client selects an appropriate manifest for the target platform.

#### Understanding Image Manifests and Digests

OCI images use content digests to identify and verify content.

A digest commonly uses SHA-256.

Example:

```text
sha256:abcdef123456...
```

A digest identifies specific content and helps ensure that the retrieved object matches its expected content.

Inspect image information:

```bash
docker image inspect nginx
```

Display the image digest information:

```bash
docker image inspect \
    --format '{{json .RepoDigests}}' \
    nginx
```

You can also inspect repository and tag information:

```bash
docker image ls --digests
```

Using image digests instead of mutable tags can help make deployments more reproducible.

For example:

```bash
docker pull nginx@sha256:YOUR_IMAGE_DIGEST
```

Replace the placeholder with a valid digest obtained from a trusted registry.

**Important:** A digest identifies content but does not automatically establish that the image publisher is trustworthy. Image provenance, signatures, and supply-chain security must also be considered.

#### Understanding the OCI Runtime Specification

The OCI Runtime Specification defines the configuration and lifecycle behavior expected from an OCI-compatible container runtime.

It describes how a container bundle is structured and how a runtime should create, start, manage, and delete containers.

The specification defines concepts such as:

- Container bundles.
- Runtime configuration.
- Root filesystem configuration.
- Process configuration.
- Namespace configuration.
- Mount configuration.
- Linux resource configuration.
- Linux capabilities.
- Hooks.
- Container lifecycle states.

A simplified runtime configuration structure looks like this:

```json
{
  "ociVersion": "1.0.2",
  "process": {
    "terminal": false,
    "user": {
      "uid": 0,
      "gid": 0
    },
    "args": [
      "sh"
    ],
    "env": [
      "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
    ],
    "cwd": "/"
  },
  "root": {
    "path": "rootfs",
    "readonly": false
  },
  "linux": {
    "namespaces": [
      {
        "type": "pid"
      },
      {
        "type": "network"
      },
      {
        "type": "mount"
      },
      {
        "type": "ipc"
      },
      {
        "type": "uts"
      }
    ]
  }
}
```

This is a simplified illustrative configuration, not a complete production-ready OCI bundle.

The actual configuration must satisfy the applicable OCI specification version and the host's runtime requirements.

#### Understanding OCI Process Configuration

The `process` section defines how the container process should be executed.

It may include:

- Terminal allocation.
- User and group IDs.
- Command arguments.
- Environment variables.
- Working directory.
- Process capabilities.
- Resource limits.
- Additional process settings.

For example:

```json
{
  "process": {
    "terminal": false,
    "user": {
      "uid": 1000,
      "gid": 1000
    },
    "args": [
      "/usr/bin/my-application",
      "--config",
      "/etc/my-application/config.yaml"
    ],
    "cwd": "/app",
    "env": [
      "APP_ENV=production"
    ]
  }
}
```

This configuration describes a process running as UID `1000` and GID `1000`.

The process starts in `/app` and receives the specified environment variable.

#### Understanding OCI Root Filesystem Configuration

The `root` section defines the container's root filesystem.

Example:

```json
{
  "root": {
    "path": "rootfs",
    "readonly": true
  }
}
```

The `path` field identifies the root filesystem directory relative to the bundle.

The `readonly` field controls whether the root filesystem is mounted read-only by the runtime.

A read-only root filesystem can improve security by preventing the application from modifying its base filesystem.

However, applications that need temporary files, logs, or writable data directories may require explicitly configured writable mounts.

#### Understanding OCI Namespace Configuration

The OCI Runtime Specification supports configuring Linux namespaces.

Example:

```json
{
  "linux": {
    "namespaces": [
      {
        "type": "pid"
      },
      {
        "type": "network"
      },
      {
        "type": "mount"
      },
      {
        "type": "ipc"
      },
      {
        "type": "uts"
      },
      {
        "type": "user"
      }
    ]
  }
}
```

Each namespace type controls isolation for a particular kernel resource.

Namespace configuration helps define which resources the container can see and interact with.

The exact isolation behavior also depends on runtime configuration, kernel support, user namespace mappings, and additional security settings.

#### Understanding OCI Hooks

OCI Runtime Specification supports lifecycle hooks.

Hooks allow external programs to execute at specific stages of the container lifecycle.

Examples of hook stages include:

- `prestart` in older specification versions.
- `createRuntime`.
- `createContainer`.
- `startContainer`.
- `poststart`.
- `poststop`.

The exact supported hooks and their semantics depend on the OCI Runtime Specification version.

Hooks can be used for specialized operations such as:

- Custom setup tasks.
- Monitoring integration.
- Network preparation.
- Cleanup operations.
- Runtime environment configuration.

Hooks must be designed carefully because they can affect container startup and shutdown behavior.

#### Understanding the OCI Distribution Specification

The OCI Distribution Specification defines an API for distributing container images and related content between clients and registries.

It provides a standardized way to interact with image registries.

Common operations include:

- Checking registry availability.
- Retrieving manifests.
- Uploading blobs.
- Downloading blobs.
- Managing image tags.
- Retrieving image indexes.

Container registries commonly implement OCI-compatible distribution APIs.

Examples include:

- Docker Hub.
- GitHub Container Registry.
- Harbor.
- Other OCI-compatible registries.

A registry allows developers to store and distribute container images.

Example:

```bash
docker pull nginx:latest
```

The Docker client communicates with the registry to retrieve the image and its required content.

Push an image:

```bash
docker push myregistry.example.com/myapp:1.0
```

The image must first be built and tagged appropriately, and authentication may be required.

The distribution specification helps different tools and registries exchange container content through a common interface.

#### Understanding the Container Runtime Interface (CRI)

The Container Runtime Interface (CRI) is an interface used by Kubernetes to communicate with container runtimes.

It defines the protocol through which Kubernetes components request container-related operations.

CRI supports operations such as:

- Creating and managing pods.
- Creating and starting containers.
- Stopping and removing containers.
- Managing container images.
- Retrieving container status.
- Retrieving runtime information.

A simplified Kubernetes runtime architecture looks like this:

```text
+----------------------------+
|        Kubernetes          |
|                            |
|         kubelet            |
+-------------+--------------+
              |
              | CRI
              |
+-------------v--------------+
|      CRI Runtime           |
|                            |
|      containerd            |
|        or                  |
|       CRI-O                |
+-------------+--------------+
              |
              v
+----------------------------+
|       OCI Runtime          |
|                            |
|       runc / crun          |
+-------------+--------------+
              |
              v
+----------------------------+
|        Linux Kernel        |
+----------------------------+
```

This is a simplified representation.

Kubernetes uses the CRI to communicate with a runtime implementation, which may then use an OCI-compatible runtime to execute containers.

**Important:** Docker Engine itself is not a CRI implementation. Kubernetes removed its built-in dockershim integration in Kubernetes 1.24. Docker-built images can still be used by Kubernetes when they conform to supported image formats.

#### Understanding OCI and Container Interoperability

OCI standards make it possible for different container tools to share compatible image and runtime formats.

For example:

- An image can be built using Docker.
- The image can be pushed to an OCI-compatible registry.
- Another compatible tool can retrieve the image.
- An OCI-compatible runtime can execute a container using the image's filesystem and configuration.

This separation reduces dependency on a single container platform.

OCI compatibility does not mean that every container engine supports every feature identically.

Networking, storage, security policies, image management, and orchestration may differ between platforms.

#### Understanding OCI Standards Best Practices

Follow these practices:

1. Prefer OCI-compatible images and registries.
2. Use trusted image sources.
3. Pin production images to immutable digests when appropriate.
4. Understand the difference between image and runtime specifications.
5. Keep runtime components updated.
6. Review image metadata and filesystem layers.
7. Use non-root users where possible.
8. Apply appropriate Linux capabilities.
9. Use seccomp and mandatory access-control profiles.
10. Avoid assuming that OCI compatibility guarantees identical platform behavior.
11. Verify image signatures and provenance where supported.
12. Follow the specifications supported by your runtime implementation.

#### Important OCI and Runtime References

- Open Container Initiative: https://opencontainers.org/
- OCI Specifications: https://github.com/opencontainers/runtime-spec
- OCI Image Specification: https://github.com/opencontainers/image-spec
- OCI Distribution Specification: https://github.com/opencontainers/distribution-spec
- containerd Documentation: https://containerd.io/docs/
- containerd GitHub Repository: https://github.com/containerd/containerd
- runc GitHub Repository: https://github.com/opencontainers/runc
- Kubernetes CRI Documentation: https://kubernetes.io/docs/concepts/containers/cri/

### Understanding the Container Runtime Lifecycle

#### Understanding the Container Lifecycle

The container lifecycle describes the different stages a container passes through from creation to removal.

A container is not simply a running process. It has configuration, filesystem resources, runtime state, and associated metadata.

A simplified lifecycle looks like this:

```text
       Image Available
              |
              v
       Container Created
              |
              v
       Container Started
              |
              v
        Running State
              |
       +------+------+
       |             |
       v             v
     Paused        Stopped
       |             |
       v             |
    Unpaused         |
       |             |
       +------+------+
              |
              v
       Container Deleted
```

Different container platforms may expose additional states and lifecycle operations.

#### Understanding Container Creation

Container creation prepares the container configuration and associated resources without necessarily starting the main application process.

For example:

```bash
docker create \
    --name web \
    nginx
```

This creates a container from the Nginx image but does not start it.

List all containers:

```bash
docker ps -a
```

Inspect its configuration:

```bash
docker inspect web
```

At this stage:

- The container has a unique identifier.
- Its configuration is stored.
- Its filesystem resources are prepared according to the engine implementation.
- Its runtime state is not running.
- The main application process has not started.

The exact preparation performed during creation depends on the container engine.

#### Understanding Container Initialization

Before the application process starts, the runtime prepares the container's execution environment.

Common operations include:

1. Preparing the root filesystem.
2. Configuring mount points.
3. Creating namespaces.
4. Configuring cgroups.
5. Applying security restrictions.
6. Configuring network resources through the container platform.
7. Preparing environment variables.
8. Setting the working directory.
9. Preparing standard input, output, and error streams.
10. Executing the configured process.

This initialization phase connects the container's image and configuration to the Linux kernel's isolation mechanisms.

#### Understanding Container Startup

After creation and initialization, the container's main process is started.

For example:

```bash
docker start web
```

Check its status:

```bash
docker ps
```

Inspect its state:

```bash
docker inspect \
    --format '{{.State.Status}}' \
    web
```

The container normally enters the running state when its main process starts successfully.

The main process is commonly identified as PID 1 inside the container's PID namespace.

For example:

```bash
docker exec web ps -ef
```

The exact process listing depends on the image and installed utilities.

#### Understanding the Container Main Process

A container remains running while its main process is running.

For example:

```bash
docker run -d \
    --name test \
    alpine \
    sleep infinity
```

The `sleep infinity` command acts as the main process.

If the main process exits, the container normally transitions to the exited state.

For example:

```bash
docker exec test sh -c 'kill 1'
```

After terminating PID 1, inspect the container:

```bash
docker ps -a
```

The container should now be stopped.

This behavior explains why a container running a short-lived command may exit immediately.

For example:

```bash
docker run alpine echo "Hello"
```

The command prints its output and exits, so the container stops.

**Important:** A container's lifecycle is tied to its main process, not to whether the container's filesystem still exists.

#### Understanding Container Process Management

A container runtime must manage the processes associated with the container.

Important process-related concepts include:

- Main process.
- Process ID.
- Parent-child relationships.
- Signals.
- Exit status.
- Standard input and output.
- Process termination.

Inspect the main process information:

```bash
docker inspect \
    --format '{{.State.Pid}}' \
    web
```

This displays the host PID associated with the container's main process.

The PID visible inside the container may differ from the PID visible on the host because of PID namespace isolation.

Inspect the host process:

```bash
ps -fp CONTAINER_HOST_PID
```

Replace `CONTAINER_HOST_PID` with the PID returned by the previous command.

This helps connect container-level process information with host-level process management.

#### Understanding Container Signals

Container engines provide commands for sending signals to container processes.

For example:

```bash
docker stop web
```

Docker normally sends the configured stop signal to the container's main process.

The default stop signal is generally `SIGTERM`.

If the process does not terminate within the configured timeout, Docker sends `SIGKILL`.

You can specify a different signal:

```bash
docker kill --signal=SIGTERM web
```

Forcefully terminate the container's main process:

```bash
docker kill web
```

The default signal for `docker kill` is `SIGKILL`.

Use graceful shutdown whenever possible because applications may need time to:

- Finish active requests.
- Flush data.
- Close database connections.
- Release resources.
- Save application state.

#### Understanding Container Stopping

A container can be stopped without deleting its configuration.

Example:

```bash
docker stop web
```

Check its status:

```bash
docker ps -a
```

The container remains available for future operations.

Start it again:

```bash
docker start web
```

Stopping a container normally terminates its running process, but the container object and its writable layer remain.

This allows administrators to restart the same container later.

#### Understanding Container Restarting

A stopped or running container can be restarted.

Example:

```bash
docker restart web
```

Docker stops the container and then starts it again.

You can specify a timeout:

```bash
docker restart --time 20 web
```

This gives the container up to the specified number of seconds to stop gracefully before forceful termination.

Restarting a container does not rebuild its image or reset its writable filesystem layer.

#### Understanding Container Pausing and Resuming

Docker can temporarily pause processes inside a container.

Pause a container:

```bash
docker pause web
```

Check its status:

```bash
docker ps
```

Resume it:

```bash
docker unpause web
```

Pausing is different from stopping.

| Operation | Behavior |
|---|---|
| Pause | Suspends container processes. |
| Unpause | Resumes suspended processes. |
| Stop | Terminates the main process through the stop procedure. |
| Restart | Stops and starts the container again. |
| Kill | Sends a signal, usually SIGKILL by default. |
| Remove | Deletes the container object and its writable container layer. |

Pausing a container does not provide a graceful application shutdown.

It is generally implemented using freezer functionality provided by the underlying platform, commonly through cgroups.

#### Understanding Container Exit Status

When a container's main process exits, its exit status is recorded.

Inspect the exit code:

```bash
docker inspect \
    --format '{{.State.ExitCode}}' \
    web
```

Display the complete state:

```bash
docker inspect \
    --format '{{json .State}}' \
    web
```

Common exit codes include:

| Exit Code | Meaning |
|---|---|
| 0 | Successful execution. |
| 1 | General application error. |
| 2 | Commonly indicates incorrect command usage or invalid arguments. |
| 126 | Command found but cannot be executed. |
| 127 | Command not found. |
| 128 | Invalid or out-of-range exit status convention. |
| 128 + N | Common convention for termination by signal N. |
| 137 | Commonly indicates termination by SIGKILL. |
| 143 | Commonly indicates termination by SIGTERM. |

These are common shell and application conventions, not universal explanations for every container exit.

An exit code of `137`, for example, does not prove that the container was terminated by the OOM killer. It can also result from an explicit SIGKILL.

Inspect the container state and logs to identify the actual cause.

#### Understanding Container Health Checks

Docker supports health checks to monitor application health.

A health check can be defined in a Dockerfile:

```dockerfile
FROM nginx:alpine

HEALTHCHECK \
    --interval=30s \
    --timeout=5s \
    --start-period=10s \
    --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
```

The health check periodically executes the configured command.

Its result can indicate whether the application is:

- Starting.
- Healthy.
- Unhealthy.

Build the image:

```bash
docker build -t health-nginx .
```

Run a container:

```bash
docker run -d \
    --name health-web \
    health-nginx
```

Inspect its health status:

```bash
docker inspect \
    --format '{{json .State.Health}}' \
    health-web
```

Health checks are useful for identifying applications that are running at the process level but not responding correctly.

**Important:** A health check does not automatically restart an unhealthy standalone Docker container. Restart policies and orchestration systems handle restart behavior separately.

#### Understanding Container Restart Policies

Docker supports restart policies that determine whether a container should restart after termination.

Common policies include:

| Policy | Description |
|---|---|
| `no` | Do not automatically restart the container. |
| `on-failure` | Restart when the container exits with a non-zero status. |
| `always` | Restart regardless of the exit status, subject to manual-stop behavior. |
| `unless-stopped` | Restart unless the container has been explicitly stopped. |

Example:

```bash
docker run -d \
    --name web \
    --restart unless-stopped \
    nginx
```

Inspect the restart policy:

```bash
docker inspect \
    --format '{{.HostConfig.RestartPolicy.Name}}' \
    web
```

Update the restart policy of an existing container:

```bash
docker update \
    --restart always \
    web
```

Restart policies are useful for long-running services.

However, they should not replace proper application monitoring and error handling.

#### Understanding Container Deletion

When a container is no longer needed, it can be removed.

First, stop it:

```bash
docker stop web
```

Remove it:

```bash
docker rm web
```

A stopped container's writable layer and container metadata are removed.

Images and separately managed named volumes are not automatically removed by ordinary container deletion.

Forcefully remove a running container:

```bash
docker rm -f web
```

This stops and removes the container.

**Warning:** Removing a container can permanently delete data stored only in its writable container layer. Use volumes or bind mounts for data that must survive container deletion.

#### Understanding Container Cleanup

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

Remove multiple categories of unused Docker resources:

```bash
docker system prune
```

Include unused volumes:

```bash
docker system prune --volumes
```

**Warning:** Cleanup commands can delete resources that may be needed later. Inspect containers, images, networks, and volumes before performing cleanup, especially when working with production data.

#### Understanding the Complete Container Runtime Lifecycle

The complete lifecycle involves coordination between the container platform, runtime components, and Linux kernel.

A simplified sequence is:

```text
+----------------------------+
|       Container Image      |
+-------------+--------------+
              |
              v
+----------------------------+
|       Container Create     |
|                            |
| Configuration and Metadata |
+-------------+--------------+
              |
              v
+----------------------------+
|      Runtime Preparation   |
|                            |
| Root Filesystem            |
| Mounts                     |
| Namespaces                 |
| cgroups                    |
| Security Settings          |
+-------------+--------------+
              |
              v
+----------------------------+
|       Container Start      |
|                            |
| Application Process        |
+-------------+--------------+
              |
              v
+----------------------------+
|       Running State        |
|                            |
| Monitor and Manage         |
+-------------+--------------+
              |
       +------+------+
       |             |
       v             v
     Pause         Stop
       |             |
       v             v
     Resume       Exited
                     |
                     v
                Container
                  Delete
                     |
                     v
                  Cleanup
```

During these stages:

- Docker Engine provides the user-facing management interface.
- containerd coordinates image and container lifecycle operations.
- A containerd shim may manage the container process.
- runc or another configured OCI runtime performs low-level execution setup.
- The Linux kernel enforces isolation and resource controls.

The architecture separates responsibilities and makes container execution more modular.

#### Troubleshooting Runtime Problems

Container runtime failures can occur during image preparation, container creation, process execution, or cleanup.

Useful diagnostic commands include:

**Check Docker status:**

```bash
sudo systemctl status docker
```

**Check containerd status:**

```bash
sudo systemctl status containerd
```

**Inspect Docker information:**

```bash
docker info
```

**Check containerd version:**

```bash
containerd --version
```

**Check runc version:**

```bash
runc --version
```

**Inspect container state:**

```bash
docker inspect web
```

**View container logs:**

```bash
docker logs web
```

**Inspect Docker daemon logs:**

```bash
sudo journalctl -u docker -n 100
```

**Inspect containerd logs:**

```bash
sudo journalctl -u containerd -n 100
```

Common runtime problems include:

| Problem | Possible Cause | Diagnostic Approach |
|---|---|---|
| Container fails to start | Invalid configuration or runtime error. | Inspect container state and Docker logs. |
| Image cannot be extracted | Storage or snapshotter problem. | Inspect containerd and storage configuration. |
| OCI runtime creation fails | Namespace, cgroup, mount, or permission problem. | Inspect runtime error messages. |
| Container exits immediately | Main process terminates. | Inspect command, logs, and exit code. |
| Container cannot access resources | Resource limits or security restrictions. | Inspect cgroups and security configuration. |
| containerd is unavailable | Daemon failure or configuration issue. | Check systemd status and journal logs. |
| Runtime reports permission errors | User namespace, filesystem, or security policy restrictions. | Inspect ownership, mappings, and security profiles. |

#### Container Runtime Best Practices

Follow these practices when managing container runtimes:

1. Keep Docker Engine, containerd, and OCI runtimes updated.
2. Use trusted and supported runtime implementations.
3. Understand the difference between high-level and low-level runtimes.
4. Use OCI-compatible images and runtime configurations.
5. Avoid modifying runtime configuration without understanding its impact.
6. Monitor container runtime services.
7. Use non-root container processes whenever possible.
8. Apply appropriate Linux capabilities and security profiles.
9. Configure resource limits for important workloads.
10. Use health checks for application-level monitoring.
11. Configure restart policies for long-running services.
12. Store persistent application data outside the container writable layer.
13. Inspect runtime logs when container creation or startup fails.
14. Avoid manually manipulating runtime-managed container directories.
15. Test runtime configuration changes in isolated environments.

#### Summary

Container runtimes provide the infrastructure required to create, configure, execute, and manage containers.

High-level runtimes such as containerd coordinate image management and container lifecycle operations, while low-level runtimes such as runc create and execute containers according to the OCI Runtime Specification.

The Linux kernel provides the fundamental isolation and resource-management mechanisms through namespaces, cgroups, capabilities, and other security features.

OCI standards define common formats and interfaces for container images, runtime configurations, and image distribution. These standards improve interoperability between different container platforms.

Understanding the complete container lifecycle—from image preparation and container creation to process execution, termination, and cleanup—helps administrators troubleshoot runtime failures and manage containerized applications more effectively.

**Additional Resources:**

- Docker Engine Documentation: https://docs.docker.com/engine/
- containerd Documentation: https://containerd.io/docs/
- containerd GitHub Repository: https://github.com/containerd/containerd
- runc GitHub Repository: https://github.com/opencontainers/runc
- Open Container Initiative: https://opencontainers.org/
- OCI Runtime Specification: https://github.com/opencontainers/runtime-spec
- OCI Image Specification: https://github.com/opencontainers/image-spec
- OCI Distribution Specification: https://github.com/opencontainers/distribution-spec
- Kubernetes Container Runtime Interface: https://kubernetes.io/docs/concepts/containers/cri/

---


## Linux Container Isolation Technologies

Linux containers rely on kernel-level isolation and resource-management mechanisms to provide separate execution environments for applications.

Unlike virtual machines, containers do not require a separate guest operating system kernel. Instead, they use the host Linux kernel while isolating processes and restricting their access to system resources.

Several Linux kernel technologies work together to provide container isolation:

- Namespaces isolate system resources and their visibility.
- Control groups (cgroups) manage and account for resource consumption.
- Capabilities divide traditional root privileges into smaller permissions.
- Seccomp restricts the system calls available to processes.
- AppArmor and SELinux provide additional mandatory access controls.

These technologies form the foundation of container security and resource management.

Understanding them helps administrators configure secure containers, troubleshoot isolation problems, and understand how container engines interact with the Linux kernel.

### Understanding Linux Namespaces

#### Understanding Linux Namespaces

A Linux namespace is a kernel feature that isolates a particular set of system resources.

Processes running inside different namespaces can have different views of the same underlying operating system resources.

Namespaces make it possible to create isolated environments in which processes cannot normally see or interact with resources belonging to other namespaces.

For example, a container can have:

- Its own process ID space.
- Its own network interfaces.
- Its own hostname.
- Its own mount points.
- Its own IPC resources.
- Its own user and group ID mappings.

Although these processes share the host kernel, namespaces provide the isolation required to make them behave as if they were operating in separate environments.

#### Understanding Linux Namespace Types

Linux provides several namespace types.

| Namespace | Flag | Purpose |
|---|---|---|
| Mount | `CLONE_NEWNS` | Isolates filesystem mount points. |
| PID | `CLONE_NEWPID` | Isolates process ID visibility. |
| Network | `CLONE_NEWNET` | Isolates network interfaces, routes, and network-related resources. |
| UTS | `CLONE_NEWUTS` | Isolates hostname and NIS domain name. |
| IPC | `CLONE_NEWIPC` | Isolates System V IPC and POSIX message queues. |
| User | `CLONE_NEWUSER` | Isolates user and group ID mappings. |
| Cgroup | `CLONE_NEWCGROUP` | Isolates the cgroup namespace view. |
| Time | `CLONE_NEWTIME` | Isolates certain system clock views. |

These namespaces can be created using Linux system calls and are commonly configured by container runtimes.

#### Understanding the PID Namespace

The PID namespace isolates process identifiers.

Processes inside a PID namespace have their own process ID numbering.

A process can appear as PID 1 inside a container while having a completely different PID on the host.

For example, inspect the host processes:

```bash
ps -ef
```

Start a container:

```bash
docker run -d \
    --name pid-test \
    alpine \
    sleep infinity
```

Inspect its processes:

```bash
docker exec pid-test ps
```

Depending on the image, the output may show:

```text
PID   USER     COMMAND
1     root     sleep infinity
```

The process appears as PID 1 inside the container.

On the host, inspect its actual PID:

```bash
docker inspect \
    --format '{{.State.Pid}}' \
    pid-test
```

You can also inspect the host process:

```bash
ps -fp "$(docker inspect \
    --format '{{.State.Pid}}' pid-test)"
```

The process has different PID values depending on the namespace from which it is viewed.

**Understanding PID 1**

The first process inside a PID namespace receives PID 1.

It has special responsibilities:

- It can act as the container's main process.
- It may need to reap orphaned child processes.
- It receives signals according to PID 1 semantics.
- It is responsible for handling process lifecycle behavior inside the namespace.

A container running a complex application may benefit from a proper init process to handle child processes and signal forwarding.

For example:

```bash
docker run -d \
    --init \
    --name app \
    alpine \
    sleep infinity
```

Docker's `--init` option runs a small init process inside the container.

**Important:** A PID namespace does not create a separate kernel. It changes process visibility and PID allocation while all processes continue to use the host kernel.

#### Understanding the Network Namespace

The network namespace isolates networking resources.

Each network namespace can have its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- ARP and neighbor tables.
- Firewall rules.
- Network sockets.
- Network protocol settings.

For example, inspect the host network interfaces:

```bash
ip link show
```

Create a container:

```bash
docker run -d \
    --name network-test \
    alpine \
    sleep infinity
```

Inspect its network interfaces:

```bash
docker exec network-test ip addr
```

The container normally has a different network view from the host.

Inspect its routing table:

```bash
docker exec network-test ip route
```

Inspect its network namespace from the host:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' network-test)

sudo nsenter -t "$PID" -n ip addr
```

The `-n` option enters the target process's network namespace.

You can also inspect network namespaces:

```bash
sudo lsns -t net
```

**Understanding Network Namespace Isolation**

Two containers can use separate network namespaces while communicating through a virtual network.

Docker commonly uses virtual Ethernet interfaces and Linux bridges to connect containers.

For example:

```text
+-----------------------------+
|          Host               |
|                             |
|       Docker Bridge         |
|          docker0            |
|          /     \            |
|         /       \           |
|        v         v          |
|     veth       veth         |
|       |          |          |
|       v          v          |
|   +-------+  +-------+      |
|   |   C1  |  |   C2  |      |
|   | netns |  | netns |      |
|   +-------+  +-------+      |
+-----------------------------+
```

Each container has its own network namespace, but Docker networking allows controlled communication between them.

#### Understanding the Mount Namespace

The mount namespace isolates filesystem mount points.

Processes in different mount namespaces can have different views of the filesystem hierarchy.

This makes it possible for a container to have its own root filesystem and mount configuration.

For example, inspect the host mounts:

```bash
findmnt
```

Run a container:

```bash
docker run -d \
    --name mount-test \
    alpine \
    sleep infinity
```

Inspect its mounts:

```bash
docker exec mount-test mount
```

The container sees its own filesystem layout rather than the complete host mount hierarchy.

Inspect the container's mount namespace:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' mount-test)

sudo nsenter -t "$PID" -m findmnt
```

The `-m` option enters the target mount namespace.

**Understanding Mount Propagation**

Mount propagation controls how mount events are shared between mount namespaces.

Common propagation types include:

| Type | Description |
|---|---|
| `private` | Mount events are not propagated to other namespaces. |
| `shared` | Mount events can propagate between members of a shared peer group. |
| `slave` | Receives mount events from a master but does not propagate them back. |
| `unbindable` | Cannot be bind-mounted and does not propagate mount events. |

Docker bind mounts support propagation options such as:

```bash
docker run -d \
    --name mount-propagation \
    --mount type=bind,src=/mnt/shared,dst=/mnt/shared,bind-propagation=rshared \
    alpine \
    sleep infinity
```

Mount propagation is especially useful in specialized workloads involving nested mounts, storage systems, and container orchestration.

#### Understanding the UTS Namespace

The UTS namespace isolates the hostname and NIS domain name.

This allows each container to have its own hostname without changing the host's hostname.

Check the host hostname:

```bash
hostname
```

Run a container:

```bash
docker run -d \
    --name hostname-test \
    --hostname app-container \
    alpine \
    sleep infinity
```

Check the container hostname:

```bash
docker exec hostname-test hostname
```

Expected output:

```text
app-container
```

The container hostname differs from the host hostname because it belongs to a separate UTS namespace.

#### Understanding the IPC Namespace

The IPC namespace isolates inter-process communication resources.

It covers resources such as:

- System V shared memory.
- System V message queues.
- System V semaphore arrays.
- POSIX message queues.

Inspect IPC resources on the host:

```bash
ipcs -a
```

Create a container:

```bash
docker run -d \
    --name ipc-test \
    alpine \
    sleep infinity
```

Inspect IPC resources inside it:

```bash
docker exec ipc-test ipcs -a
```

The container normally has an isolated IPC environment.

IPC namespaces are useful when applications use shared memory or other IPC mechanisms and should not share those resources with unrelated workloads.

#### Understanding the User Namespace

The user namespace isolates user and group ID mappings.

It allows a process to have a different UID or GID inside a container than it has on the host.

For example, a process can run as UID 0 inside a container while mapping to an unprivileged UID on the host.

This helps reduce the impact of container process compromise.

Inspect user namespace mappings:

```bash
cat /proc/self/uid_map
```

Inspect group mappings:

```bash
cat /proc/self/gid_map
```

Run a container:

```bash
docker run -d \
    --name user-test \
    alpine \
    sleep infinity
```

Inspect its user mapping:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' user-test)

sudo cat "/proc/$PID/uid_map"
```

A typical mapping has three columns:

```text
inside_uid   outside_uid   length
```

For example:

```text
0 100000 65536
```

This represents a mapping of container UIDs starting at 0 to host UIDs starting at 100000, covering 65536 IDs.

The actual mapping depends on the configured user namespace.

**Understanding Rootless Containers**

Rootless containers run the container engine and containers without requiring the engine itself to run as host root.

They commonly use user namespaces to map container identities to unprivileged host identities.

Benefits include:

- Reduced reliance on host root privileges.
- Improved isolation between container workloads and the host.
- Reduced impact of certain container security failures.

Rootless operation can introduce additional networking, storage, and resource-management considerations.

#### Understanding the Cgroup Namespace

The cgroup namespace isolates the view of the cgroup hierarchy.

Processes inside a cgroup namespace can see a different cgroup path from the one visible on the host.

Inspect the current cgroup information:

```bash
cat /proc/self/cgroup
```

Inspect the container's cgroup information:

```bash
docker exec network-test cat /proc/self/cgroup
```

The exact output depends on the host's cgroup version and container configuration.

The cgroup namespace changes visibility, but it does not independently impose CPU or memory limits.

Resource control is handled by the cgroup hierarchy itself.

#### Understanding the Time Namespace

The time namespace isolates certain system clock views.

It primarily affects:

- `CLOCK_MONOTONIC`
- `CLOCK_BOOTTIME`

Time namespaces can provide offsets for these clocks.

They are useful for specialized workloads, checkpoint/restore operations, and environments requiring different monotonic time views.

They do not provide a completely independent real-time clock or automatically change the host's system time.

Inspect available time namespace information:

```bash
lsns -t time
```

Inspect the current process's time namespace:

```bash
readlink /proc/self/ns/time
```

Kernel and runtime support is required for time namespace functionality.

#### Inspecting Linux Namespaces

Linux exposes namespace information through the `/proc` filesystem.

Inspect the namespaces of the current shell:

```bash
ls -l /proc/self/ns/
```

Example output:

```text
cgroup -> cgroup:[4026531835]
ipc    -> ipc:[4026531839]
mnt    -> mnt:[4026531841]
net    -> net:[4026531992]
pid    -> pid:[4026531836]
user   -> user:[4026531837]
uts    -> uts:[4026531838]
```

The numeric identifiers represent namespace inode numbers.

Processes that share a namespace generally reference the same namespace inode.

Inspect namespaces for a specific process:

```bash
ls -l /proc/PID/ns/
```

Replace `PID` with the process ID.

List namespaces across the system:

```bash
sudo lsns
```

List only PID namespaces:

```bash
sudo lsns -t pid
```

List network namespaces:

```bash
sudo lsns -t net
```

List mount namespaces:

```bash
sudo lsns -t mnt
```

These commands are useful for identifying namespace relationships and troubleshooting isolation problems.

#### Working with nsenter

`nsenter` allows an administrator to execute a command inside the namespaces of another process.

It is particularly useful for debugging containers from the host.

Syntax:

```bash
nsenter [options] -- command
```

Common namespace options:

| Option | Namespace |
|---|---|
| `-t PID` | Target process |
| `-m` | Mount |
| `-n` | Network |
| `-p` | PID |
| `-u` | UTS |
| `-i` | IPC |
| `-U` | User |
| `-C` | Cgroup |
| `-T` | Time |

Example:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' network-test)

sudo nsenter -t "$PID" -n ip addr
```

Enter the container's network namespace and inspect its routing table:

```bash
sudo nsenter -t "$PID" -n ip route
```

Enter its UTS namespace:

```bash
sudo nsenter -t "$PID" -u hostname
```

Enter multiple namespaces:

```bash
sudo nsenter -t "$PID" -n -m -u ip addr
```

**Important:** Entering namespaces can expose powerful access to container resources. Use `nsenter` carefully and only with processes and environments you are authorized to inspect.

#### Working with unshare

The `unshare` command creates a new namespace for a process.

It is useful for experimenting with namespace isolation without creating a Docker container.

Create a new UTS namespace:

```bash
sudo unshare --uts bash
```

Change the hostname inside the namespace:

```bash
hostname isolated-host
```

Check the hostname:

```bash
hostname
```

Exit the shell:

```bash
exit
```

Check the host hostname again:

```bash
hostname
```

The host hostname remains unchanged.

Create a new network namespace:

```bash
sudo unshare --net bash
```

Inspect network interfaces:

```bash
ip addr
```

The new network namespace normally contains only its loopback interface, which may initially be down.

Bring it up:

```bash
ip link set lo up
```

Exit:

```bash
exit
```

Create a new PID namespace:

```bash
sudo unshare --pid --fork --mount-proc bash
```

Inspect processes:

```bash
ps -ef
```

The process list is isolated according to the new PID namespace.

**Important:** Namespace experiments should be performed in a test environment. Some namespace operations require privileges, kernel support, and careful handling of mount and process configuration.

#### Understanding Namespace Security Limitations

Namespaces provide resource isolation, but they are not a complete security boundary by themselves.

For example:

- Containers still share the host kernel.
- Privileged containers can weaken namespace isolation.
- Shared namespaces can expose resources between containers.
- Host filesystem mounts can expose sensitive files.
- Kernel vulnerabilities may allow isolation boundaries to be bypassed.
- Excessive capabilities can increase the impact of compromise.

Namespaces should be combined with cgroups, capabilities, Seccomp, and mandatory access controls.

### Understanding Control Groups (cgroups)

#### Understanding Control Groups

Control groups, commonly called cgroups, are Linux kernel mechanisms used to organize processes into hierarchical groups and manage their resource consumption.

They allow administrators and container platforms to monitor, limit, and control the resources available to processes.

Cgroups are especially important in container environments because they prevent one container from consuming an unreasonable amount of host resources.

Resources managed by cgroups can include:

- CPU time.
- Memory.
- Block I/O.
- Process counts.
- CPU sets.
- Device access, depending on the cgroup version and implementation.

For example, a container can be configured with:

```bash
docker run -d \
    --name limited-app \
    --memory=512m \
    --cpus=1 \
    --pids-limit=100 \
    alpine \
    sleep infinity
```

This configuration establishes resource constraints for the container.

#### Understanding cgroups Architecture

Cgroups organize processes into a hierarchy.

A process belongs to a cgroup, and resource controllers apply policies to that group.

A simplified hierarchy looks like this:

```text
/
|
+---- system.slice
|       |
|       +---- docker.service
|
+---- user.slice
|       |
|       +---- user-1000.slice
|
+---- machine.slice
        |
        +---- container-group
                |
                +---- container-1
                |
                +---- container-2
```

The actual hierarchy depends on the host's cgroup version and system configuration.

Cgroups allow administrators to organize workloads and apply resource-management policies.

#### Understanding cgroups v1

Cgroups v1 uses multiple controller-specific hierarchies.

Different controllers can have separate hierarchies.

Common controllers include:

| Controller | Purpose |
|---|---|
| cpu | Controls CPU scheduling allocation. |
| cpuacct | Accounts for CPU usage. |
| memory | Controls and accounts for memory. |
| blkio | Controls block I/O access and accounting. |
| pids | Limits the number of processes and tasks. |
| cpuset | Controls CPU and memory-node placement. |
| devices | Controls access to devices. |
| freezer | Supports freezing and thawing tasks. |

Cgroups v1 can expose different controller mount points.

Inspect mounted cgroup filesystems:

```bash
mount | grep cgroup
```

Inspect available controllers:

```bash
cat /proc/cgroups
```

Inspect the process's cgroup membership:

```bash
cat /proc/self/cgroup
```

The exact output depends on which controllers are enabled and how the system is configured.

#### Understanding cgroups v2

Cgroups v2 provides a unified hierarchy.

Unlike cgroups v1, it uses a single unified hierarchy for resource controllers.

Important characteristics include:

- Unified resource hierarchy.
- Consistent controller interfaces.
- Improved resource accounting.
- Simplified process organization.
- Improved resource delegation.
- Unified control files.

Cgroups v2 is the default architecture on many modern Linux distributions.

Check the cgroup version:

```bash
stat -fc %T /sys/fs/cgroup
```

Typical output for cgroups v2:

```text
cgroup2fs
```

Inspect the cgroup mount:

```bash
mount | grep cgroup
```

Inspect available controllers:

```bash
cat /sys/fs/cgroup/cgroup.controllers
```

Inspect enabled controllers for the current hierarchy:

```bash
cat /sys/fs/cgroup/cgroup.subtree_control
```

The available controllers depend on kernel configuration, systemd delegation, and the current cgroup hierarchy.

#### Comparing cgroups v1 and v2

| Feature | cgroups v1 | cgroups v2 |
|---|---|---|
| Hierarchy | Multiple controller-specific hierarchies | Unified hierarchy |
| Controller management | Separate controller interfaces | Unified controller model |
| Resource accounting | Controller-specific | Unified interfaces |
| Process organization | Can differ between controllers | Consistent hierarchy |
| Configuration | More complex | More consistent |
| Modern Linux support | Legacy but still present | Preferred on modern systems |

Cgroups v2 is generally preferred for new deployments, although some environments still use v1 or hybrid configurations.

#### Understanding cgroup Filesystem

Cgroup information is exposed through virtual filesystems.

For cgroups v2, the common mount point is:

```text
/sys/fs/cgroup/
```

Inspect the directory:

```bash
ls -la /sys/fs/cgroup/
```

Common cgroup v2 files include:

| File | Purpose |
|---|---|
| `cgroup.controllers` | Lists controllers available to the cgroup. |
| `cgroup.subtree_control` | Shows controllers enabled for child cgroups. |
| `cgroup.procs` | Lists process IDs in the cgroup. |
| `cgroup.events` | Reports cgroup events. |
| `cgroup.stat` | Provides cgroup statistics. |
| `cpu.max` | Controls CPU bandwidth. |
| `cpu.stat` | Reports CPU usage statistics. |
| `memory.max` | Sets the maximum memory usage. |
| `memory.current` | Reports current memory usage. |
| `memory.stat` | Reports detailed memory statistics. |
| `memory.events` | Reports memory-related events. |
| `pids.max` | Sets the maximum number of processes/tasks. |
| `pids.current` | Reports the current process/task count. |
| `io.max` | Controls block I/O limits. |
| `io.stat` | Reports block I/O statistics. |

Not every file is available in every cgroup.

Controller availability and enabled state determine which resource files appear.

#### Understanding CPU Limits

Cgroups can control how much CPU time a process group receives.

In cgroups v2, the `cpu.max` file controls CPU bandwidth.

Its format is:

```text
MAX PERIOD
```

For example:

```text
50000 100000
```

This represents a quota of 50 milliseconds of CPU time within a 100-millisecond period.

It corresponds to approximately half of one CPU's time.

A value of:

```text
100000 100000
```

represents approximately one CPU's time.

Inspect CPU limits:

```bash
cat /sys/fs/cgroup/cpu.max
```

Inspect CPU statistics:

```bash
cat /sys/fs/cgroup/cpu.stat
```

Docker provides a simpler interface:

```bash
docker run -d \
    --name cpu-limited \
    --cpus=1 \
    alpine \
    sleep infinity
```

Inspect the container configuration:

```bash
docker inspect \
    --format '{{.HostConfig.NanoCpus}}' \
    cpu-limited
```

You can also specify CPU quota and period explicitly:

```bash
docker run -d \
    --name cpu-quota \
    --cpu-period=100000 \
    --cpu-quota=50000 \
    alpine \
    sleep infinity
```

This limits the container to approximately half of one CPU's available time.

**Understanding CPU Shares and Weight**

CPU weight determines relative CPU allocation when competing workloads need CPU time.

In Docker:

```bash
docker run -d \
    --name weighted-app \
    --cpu-shares=512 \
    alpine \
    sleep infinity
```

CPU shares or weights are relative priorities, not fixed CPU limits.

A container with a higher CPU weight can receive a larger share of available CPU time under contention.

#### Understanding Memory Limits

Cgroups can restrict the memory available to a group of processes.

In cgroups v2, `memory.max` defines the maximum memory limit.

Inspect the current memory usage:

```bash
cat /sys/fs/cgroup/memory.current
```

Inspect the maximum memory limit:

```bash
cat /sys/fs/cgroup/memory.max
```

Inspect detailed memory statistics:

```bash
cat /sys/fs/cgroup/memory.stat
```

Set a Docker memory limit:

```bash
docker run -d \
    --name memory-limited \
    --memory=512m \
    alpine \
    sleep infinity
```

Set a memory limit and swap allowance:

```bash
docker run -d \
    --name memory-swap \
    --memory=512m \
    --memory-swap=1g \
    alpine \
    sleep infinity
```

The precise meaning of Docker's memory and swap options depends on the host's swap configuration and kernel support.

**Understanding Memory Pressure**

When a cgroup approaches its memory limit, the kernel may reclaim memory.

If memory cannot be reclaimed sufficiently, the kernel can invoke the OOM killer.

A container process may then be terminated.

Inspect container memory usage:

```bash
docker stats memory-limited
```

Inspect memory-related cgroup events:

```bash
cat /sys/fs/cgroup/memory.events
```

For a specific container, inspect its cgroup path and corresponding memory files.

**Important:** A container memory limit is not the same as reserving that amount of physical RAM. It is a maximum constraint on accounted memory usage.

#### Understanding Process Limits with cgroups

The pids controller limits the number of processes and tasks in a cgroup.

This helps prevent a workload from creating an excessive number of processes or threads.

In cgroups v2, the relevant files include:

- `pids.max`
- `pids.current`
- `pids.events`

Inspect the current process count:

```bash
cat /sys/fs/cgroup/pids.current
```

Inspect the maximum:

```bash
cat /sys/fs/cgroup/pids.max
```

Set a process limit in Docker:

```bash
docker run -d \
    --name process-limited \
    --pids-limit=100 \
    alpine \
    sleep infinity
```

This limits the number of tasks in the container's cgroup.

The pids controller counts tasks, including threads, rather than only traditional process IDs.

#### Understanding Block I/O Limits

Cgroups can control and account for block device I/O.

In cgroups v2, important files include:

- `io.max`
- `io.stat`
- `io.weight`

The `io.max` interface can limit read and write bandwidth or IOPS for specific devices.

Docker supports block I/O controls through options such as:

```bash
docker run -d \
    --name io-limited \
    --device-read-bps=/dev/sda:10mb \
    --device-write-bps=/dev/sda:10mb \
    alpine \
    sleep infinity
```

The device must exist and be supported by the host configuration.

Block I/O controls depend on kernel support, cgroup version, storage configuration, and the actual block device used by the workload.

#### Understanding CPU Sets

The cpuset controller allows administrators to restrict processes to specific CPU cores and memory nodes.

For example:

```bash
docker run -d \
    --name cpu-pinned \
    --cpuset-cpus="0,1" \
    alpine \
    sleep infinity
```

This restricts the container to CPU cores 0 and 1.

Inspect the container's configuration:

```bash
docker inspect \
    --format '{{.HostConfig.CpusetCpus}}' \
    cpu-pinned
```

CPU pinning can be useful for workloads requiring predictable CPU placement.

However, pinning containers to specific cores should be planned carefully because it can reduce scheduling flexibility.

#### Inspecting Container cgroups

Docker exposes container resource usage through its management interface.

Display running containers:

```bash
docker ps
```

Monitor resource usage:

```bash
docker stats
```

Inspect one container:

```bash
docker stats limited-app
```

Display detailed container configuration:

```bash
docker inspect limited-app
```

Inspect the container's host PID:

```bash
docker inspect \
    --format '{{.State.Pid}}' \
    limited-app
```

Inspect the process cgroup membership:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' limited-app)

sudo cat "/proc/$PID/cgroup"
```

On a cgroups v2 system, the output commonly includes a unified hierarchy path.

Use that path to locate the relevant cgroup directory under `/sys/fs/cgroup`.

**Important:** Docker and systemd manage cgroup hierarchies. Avoid manually modifying runtime-managed cgroup files for active containers unless you fully understand the implications.

#### Understanding systemd and cgroups

Systemd uses cgroups to organize and manage system services.

For example, services are commonly placed inside:

```text
/system.slice/
```

Inspect a service's cgroup:

```bash
systemctl status docker
```

Display the cgroup tree:

```bash
systemd-cgls
```

Inspect resource usage:

```bash
systemd-cgtop
```

Inspect the cgroup path for a service:

```bash
systemctl show docker \
    --property=ControlGroup
```

Systemd also provides resource-control properties.

For example, configure a service's CPU quota:

```bash
sudo systemctl set-property docker.service CPUQuota=50%
```

This applies a runtime resource-control property to the service.

Persistent configuration can be managed using systemd drop-in files.

**Important:** Changing resource limits for critical services can affect system stability and application performance. Test changes before applying them to production services.

#### Understanding cgroups Best Practices

1. Set memory limits for containers with predictable resource requirements.
2. Use CPU limits for workloads that should not consume unlimited CPU time.
3. Apply PID limits to reduce fork-bomb and process-exhaustion risks.
4. Monitor resource usage with `docker stats`.
5. Understand the difference between CPU weight and CPU quota.
6. Monitor memory pressure and OOM events.
7. Use cgroups v2 when supported and appropriate.
8. Understand how systemd and the container runtime manage cgroups.
9. Avoid manually modifying active runtime-managed cgroups.
10. Test resource limits under realistic workload conditions.

### Understanding Capabilities

#### Understanding Linux Capabilities

Traditionally, Linux grants extensive privileges to the root user.

A process running as root can perform many privileged operations that ordinary users cannot.

Linux capabilities divide these traditional root privileges into smaller, independently assignable permissions.

This allows administrators to grant a process only the privileges required for its operation.

For example, a container may need permission to bind to a privileged network port without requiring unrestricted root privileges.

Linux capabilities help implement this principle of least privilege.

#### Understanding Capability Sets

Linux processes can have several capability sets.

Important capability sets include:

| Capability Set | Purpose |
|---|---|
| Permitted | Capabilities the process is allowed to possess. |
| Effective | Capabilities currently used for permission checks. |
| Inheritable | Capabilities that can be inherited across certain execution transitions. |
| Bounding | Limits capabilities that can be acquired through certain privilege transitions. |
| Ambient | Capabilities preserved across execution of programs under specific conditions. |

These sets influence how a process gains and uses privileged permissions.

Inspect the capabilities of the current shell:

```bash
grep '^Cap' /proc/self/status
```

Example output:

```text
CapInh: 0000000000000000
CapPrm: 00000000a80425fb
CapEff: 00000000a80425fb
CapBnd: 00000000a80425fb
CapAmb: 0000000000000000
```

The values are hexadecimal bitmasks representing capability sets.

#### Understanding Common Linux Capabilities

Linux provides many individual capabilities.

Some important examples include:

| Capability | Purpose |
|---|---|
| `CAP_CHOWN` | Change file ownership. |
| `CAP_DAC_OVERRIDE` | Bypass certain discretionary access-control checks. |
| `CAP_DAC_READ_SEARCH` | Bypass certain file read and directory search permissions. |
| `CAP_FOWNER` | Bypass certain ownership checks. |
| `CAP_FSETID` | Preserve or set file set-user-ID and set-group-ID bits under specified conditions. |
| `CAP_KILL` | Send signals without ordinary ownership restrictions. |
| `CAP_SETGID` | Manipulate process group IDs and supplementary groups. |
| `CAP_SETUID` | Manipulate process user IDs. |
| `CAP_NET_BIND_SERVICE` | Bind to privileged Internet ports. |
| `CAP_NET_RAW` | Use raw and packet sockets. |
| `CAP_NET_ADMIN` | Perform various network administration operations. |
| `CAP_SYS_ADMIN` | Perform a broad set of system administration operations. |
| `CAP_SYS_CHROOT` | Use the `chroot` system call. |
| `CAP_SYS_PTRACE` | Trace and inspect other processes under specified conditions. |
| `CAP_SYS_RESOURCE` | Override certain resource limits. |
| `CAP_SYS_TIME` | Change system clocks. |
| `CAP_MKNOD` | Create special files using `mknod`. |
| `CAP_AUDIT_WRITE` | Write records to the kernel auditing system. |
| `CAP_SYSLOG` | Perform certain privileged kernel logging operations. |

**Important:** `CAP_SYS_ADMIN` is extremely broad and should not be granted casually.

#### Understanding Capability Names and Values

Capabilities have numeric identifiers in the Linux kernel.

The `capsh` utility can display capability information in a readable format.

Install it on Debian or Ubuntu:

```bash
sudo apt install libcap2-bin
```

On Fedora:

```bash
sudo dnf install libcap
```

Display current capabilities:

```bash
capsh --print
```

Convert a capability name into a numeric representation:

```bash
capsh --supports=cap_net_raw
```

Check whether the current process has a capability:

```bash
capsh --has-p=cap_net_raw
```

Inspect capabilities using `getcap`:

```bash
getcap /usr/bin/ping
```

The exact output depends on the installed binary and distribution configuration.

#### Understanding File Capabilities

Linux supports assigning capabilities directly to executable files.

This allows a program to perform specific privileged operations without requiring the entire program to run with full root privileges.

The `setcap` command assigns file capabilities.

Example:

```bash
sudo setcap cap_net_raw+ep /path/to/program
```

This assigns `CAP_NET_RAW` with effective and permitted flags to the executable.

Inspect the assigned capability:

```bash
getcap /path/to/program
```

Remove file capabilities:

```bash
sudo setcap -r /path/to/program
```

**Important:** File capabilities can increase the security impact of executable files. Only assign them to trusted programs and review their requirements carefully.

#### Understanding Docker Container Capabilities

Docker uses Linux capabilities to restrict the privileges available to container processes.

By default, Docker applies a predefined capability set rather than granting every capability available to the host root user.

This reduces the potential impact of container compromise.

Inspect the capability configuration of a container:

```bash
docker inspect \
    --format '{{json .HostConfig.CapAdd}}' \
    my-container
```

Inspect capabilities inside a running container:

```bash
docker exec my-container sh -c \
    'grep "^Cap" /proc/self/status'
```

The actual capability values depend on the Docker configuration, user settings, and runtime environment.

#### Adding Capabilities to Containers

Docker allows administrators to add specific capabilities.

For example:

```bash
docker run -d \
    --name network-monitor \
    --cap-add=NET_RAW \
    alpine \
    sleep infinity
```

The container receives `CAP_NET_RAW`.

This capability may be required by networking tools that use raw sockets.

Another example:

```bash
docker run -d \
    --name bind-service \
    --cap-add=NET_BIND_SERVICE \
    alpine \
    sleep infinity
```

This grants permission to bind to privileged network ports.

Add multiple capabilities:

```bash
docker run -d \
    --name custom-container \
    --cap-add=NET_RAW \
    --cap-add=NET_BIND_SERVICE \
    alpine \
    sleep infinity
```

Grant only the capabilities required by the application.

#### Dropping Capabilities

Docker also supports removing capabilities.

Example:

```bash
docker run -d \
    --name restricted-app \
    --cap-drop=ALL \
    alpine \
    sleep infinity
```

This drops all capabilities from the container's default capability set.

You can then add back only the required capabilities:

```bash
docker run -d \
    --name restricted-web \
    --cap-drop=ALL \
    --cap-add=NET_BIND_SERVICE \
    nginx
```

This approach follows the principle of least privilege.

However, some applications require additional capabilities for normal operation. Test the workload before applying restrictive settings in production.

#### Understanding Privileged Containers

Docker supports privileged containers:

```bash
docker run --privileged alpine
```

Privileged containers receive significantly broader access to host devices and kernel capabilities than ordinary containers.

Depending on the Docker version and configuration, privileged mode also relaxes or changes other security restrictions.

Potential consequences include:

- Increased device access.
- Broader Linux capabilities.
- Weaker isolation boundaries.
- Increased risk of host compromise.

**Warning:** Avoid using `--privileged` for ordinary applications. It should only be used when a workload genuinely requires the additional access and the security implications are understood.

#### Understanding the Principle of Least Privilege

The principle of least privilege means giving a process only the permissions required to perform its intended tasks.

For container workloads:

1. Avoid running applications as root when possible.
2. Drop unnecessary capabilities.
3. Add only explicitly required capabilities.
4. Avoid `--privileged`.
5. Restrict access to host devices.
6. Use read-only filesystem mounts when practical.
7. Combine capabilities with Seccomp and AppArmor or SELinux.
8. Review permissions whenever an application is updated.

### Understanding Seccomp and Security Profiles

#### Understanding Seccomp

Seccomp (Secure Computing Mode) is a Linux kernel security feature that restricts the system calls a process can execute.

Applications interact with the Linux kernel through system calls.

Examples include:

- `openat`
- `read`
- `write`
- `socket`
- `connect`
- `clone`
- `execve`
- `mount`
- `ptrace`

A process normally has access to a large collection of system calls.

Seccomp can reduce this attack surface by restricting which calls are allowed.

For example, a containerized application that does not need to modify mount points should not necessarily have access to the `mount` system call.

Seccomp filters are commonly implemented using Berkeley Packet Filter (BPF) programs.

These filters inspect system call information and determine what action the kernel should take.

#### Understanding Seccomp Modes

Linux supports different seccomp operating modes.

**Strict Mode**

Strict seccomp mode permits only a very limited set of system calls.

Historically, this includes a small group of calls such as:

- `read`
- `write`
- `_exit`
- `sigreturn`

This mode is highly restrictive and is unsuitable for most general-purpose applications.

**Filter Mode**

Seccomp filter mode allows administrators to define custom rules.

Filters can evaluate:

- System call numbers.
- System call arguments.
- Other supported syscall metadata.

Based on the filter result, the kernel can:

- Allow the system call.
- Return an error.
- Send a signal.
- Terminate the process.
- Log the attempted operation.
- Notify a userspace supervisor.

Filter mode is the primary mechanism used by modern container security profiles.

#### Understanding Seccomp Actions

Seccomp filters can return different actions.

| Action | Behavior |
|---|---|
| `SECCOMP_RET_ALLOW` | Allows the system call. |
| `SECCOMP_RET_ERRNO` | Returns an error instead of executing the call. |
| `SECCOMP_RET_KILL_PROCESS` | Terminates the process. |
| `SECCOMP_RET_KILL_THREAD` | Terminates the calling thread. |
| `SECCOMP_RET_TRAP` | Sends a SIGSYS signal. |
| `SECCOMP_RET_LOG` | Allows the call while requesting logging when supported. |
| `SECCOMP_RET_TRACE` | Notifies a ptrace tracer when configured. |
| `SECCOMP_RET_USER_NOTIF` | Notifies a userspace listener for handling the request. |

The exact behavior depends on the kernel version and the configured seccomp filter.

#### Understanding Docker Seccomp Profiles

Docker supports Seccomp profiles to restrict container system calls.

Docker uses a default Seccomp profile unless configured otherwise.

The default profile blocks or restricts certain system calls that are unnecessary or potentially dangerous for common container workloads.

Run a container with the default Seccomp profile:

```bash
docker run -d \
    --name seccomp-default \
    alpine \
    sleep infinity
```

Disable Seccomp filtering:

```bash
docker run -d \
    --name seccomp-unconfined \
    --security-opt seccomp=unconfined \
    alpine \
    sleep infinity
```

**Warning:** Disabling Seccomp removes an important security layer. Avoid `seccomp=unconfined` unless there is a specific, justified requirement.

Inspect container security configuration:

```bash
docker inspect seccomp-default
```

The effective profile may be inherited from Docker's defaults or explicitly supplied by the administrator.

#### Understanding Custom Seccomp Profiles

Docker supports custom Seccomp profiles written in JSON.

A profile defines:

- Default action.
- Architectures.
- System call rules.
- System call names.
- Argument filters.
- Rule-specific actions.

A simplified example:

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": [
    "SCMP_ARCH_X86_64"
  ],
  "syscalls": [
    {
      "names": [
        "read",
        "write",
        "openat",
        "close",
        "fstat",
        "mmap",
        "mprotect",
        "munmap",
        "brk",
        "exit_group"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

This is an illustrative restrictive profile, not a general-purpose Docker profile.

Real applications require many additional system calls. An incomplete profile can prevent applications from starting or functioning correctly.

Run a container with a custom profile:

```bash
docker run -d \
    --name custom-seccomp \
    --security-opt seccomp=/path/to/profile.json \
    alpine \
    sleep infinity
```

The profile must exist on the Docker daemon host and must be valid for the runtime.

**Important:** Seccomp filters restrict system calls but do not replace filesystem permissions, namespaces, capabilities, or mandatory access controls.

#### Understanding AppArmor

AppArmor is a Linux Security Module (LSM) that provides mandatory access control.

It restricts what programs can access based on security profiles.

An AppArmor profile can control access to:

- Files and directories.
- Network operations.
- Capabilities.
- Mount operations.
- Other supported system resources.

AppArmor commonly uses path-based rules.

For example, a profile can allow an application to read files under `/etc/myapp/` while denying access to unrelated directories.

Check whether AppArmor is available:

```bash
sudo aa-status
```

Check its service:

```bash
sudo systemctl status apparmor
```

List loaded profiles:

```bash
sudo aa-status --verbose
```

On systems using AppArmor, Docker can apply an AppArmor profile to a container.

For example:

```bash
docker run -d \
    --name apparmor-container \
    --security-opt apparmor=docker-default \
    alpine \
    sleep infinity
```

The profile must be available and supported by the host.

#### Understanding AppArmor Modes

AppArmor commonly supports two important profile modes:

| Mode | Description |
|---|---|
| Enforce | Enforces profile restrictions and blocks disallowed operations. |
| Complain | Reports policy violations without enforcing most restrictions. |

Check profile status:

```bash
sudo aa-status
```

Set a profile to enforce mode:

```bash
sudo aa-enforce /etc/apparmor.d/example-profile
```

Set a profile to complain mode:

```bash
sudo aa-complain /etc/apparmor.d/example-profile
```

Reload profiles:

```bash
sudo systemctl reload apparmor
```

The exact commands and profile paths depend on the distribution.

Complain mode is useful when developing or troubleshooting policies, but it should not be treated as equivalent to enforcing security.

#### Understanding SELinux

SELinux (Security-Enhanced Linux) is another Linux Security Module that provides mandatory access control.

It was originally developed by the United States National Security Agency and is now maintained as part of the Linux security ecosystem.

SELinux uses labels and security policies to control access between processes and resources.

Unlike traditional discretionary access control, SELinux can restrict access even when ordinary Unix file permissions would allow it.

SELinux is commonly used by:

- Fedora.
- Red Hat Enterprise Linux.
- CentOS Stream.
- Rocky Linux.
- AlmaLinux.

Check SELinux status:

```bash
getenforce
```

Possible output:

```text
Enforcing
```

Other possible states include:

- `Permissive`
- `Disabled`

Display detailed status:

```bash
sestatus
```

#### Understanding SELinux Security Contexts

SELinux assigns security contexts to processes and objects.

A context commonly contains:

```text
user:role:type:level
```

For example:

```text
system_u:system_r:container_t:s0
```

Inspect file security contexts:

```bash
ls -Z
```

Inspect process security contexts:

```bash
ps -eZ
```

Inspect a specific file:

```bash
ls -Z /etc/passwd
```

SELinux policies use these contexts to determine which operations are permitted.

#### Understanding SELinux and Containers

Container runtimes can use SELinux to isolate container processes and restrict access to host resources.

Container processes commonly run with container-specific SELinux types.

For example:

```text
container_t
```

Docker supports SELinux-related security options for bind mounts.

Example:

```bash
docker run -d \
    --name selinux-container \
    -v /srv/app-data:/app/data:Z \
    nginx
```

The `:Z` option requests a private SELinux label for the mounted content.

Another option is:

```bash
docker run -d \
    --name shared-container \
    -v /srv/shared-data:/app/data:z \
    nginx
```

The `:z` option requests a shared SELinux label suitable for access by multiple containers.

**Important:** SELinux labeling options affect host filesystem security contexts. Use them carefully, especially with directories containing system or application data. Do not apply `:Z` or `:z` indiscriminately to sensitive host directories.

#### Comparing AppArmor and SELinux

Both AppArmor and SELinux provide mandatory access control, but they use different policy models.

| Feature | AppArmor | SELinux |
|---|---|---|
| Policy model | Primarily path-based | Label-based |
| Security contexts | Profile-based restrictions | Security labels and types |
| Configuration | Generally simpler for common policies | More extensive policy model |
| Common distributions | Ubuntu and other distributions | Fedora and RHEL-based distributions |
| Enforcement | Enforce and complain modes | Enforcing, permissive, and disabled modes |
| Container integration | Supported by Docker and runtimes | Supported by Docker and runtimes |

Both technologies can provide valuable additional protection for container workloads.

The choice depends on the host distribution, operational requirements, and available security infrastructure.

#### Understanding Docker Security Profiles

Docker can apply multiple security restrictions to containers.

Important security mechanisms include:

| Mechanism | Purpose |
|---|---|
| Namespaces | Isolate process and system resource visibility. |
| cgroups | Control and account for resource consumption. |
| Capabilities | Restrict privileged operations. |
| Seccomp | Restrict system calls. |
| AppArmor | Enforce application-specific mandatory access controls. |
| SELinux | Enforce label-based mandatory access controls. |
| Read-only root filesystem | Prevent modifications to the container root filesystem. |
| User namespace remapping | Map container identities to different host identities. |

These mechanisms complement each other.

No single mechanism provides complete container security.

#### Applying Container Security Best Practices

A secure container configuration should minimize privileges and reduce the available attack surface.

**Run Containers as Non-Root Users**

Avoid running applications as root whenever possible.

Example:

```dockerfile
FROM alpine

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

USER appuser

CMD ["sh"]
```

Build and run the image:

```bash
docker build -t nonroot-app .
```

```bash
docker run --rm nonroot-app id
```

**Drop Unnecessary Capabilities**

Start with a minimal capability set:

```bash
docker run -d \
    --name secure-app \
    --cap-drop=ALL \
    alpine \
    sleep infinity
```

Add only the permissions required by the application.

**Use Read-Only Root Filesystems**

Prevent applications from modifying their root filesystem:

```bash
docker run -d \
    --name readonly-app \
    --read-only \
    --tmpfs /tmp \
    alpine \
    sleep infinity
```

The application can use `/tmp` for temporary data while the root filesystem remains read-only.

**Set Resource Limits**

Apply memory, CPU, and process limits:

```bash
docker run -d \
    --name limited-app \
    --memory=512m \
    --cpus=1 \
    --pids-limit=100 \
    alpine \
    sleep infinity
```

**Use the Default Seccomp Profile**

Avoid disabling Seccomp without a specific reason.

```bash
docker run -d \
    --name seccomp-app \
    alpine \
    sleep infinity
```

**Avoid Privileged Containers**

Do not use:

```bash
docker run --privileged ...
```

unless the workload requires broad host-level access.

**Restrict Host Filesystem Access**

Avoid unnecessary bind mounts of sensitive host directories.

Prefer explicitly mounting only the application data directories required by the workload.

**Use Trusted Images**

Pull images from trusted registries and verify their provenance when possible.

**Monitor Container Security**

Inspect container configuration:

```bash
docker inspect secure-app
```

Monitor resource usage:

```bash
docker stats secure-app
```

Review runtime and system logs:

```bash
sudo journalctl -u docker
```

#### Understanding Defense in Depth

Container security should use multiple independent protection mechanisms.

A simplified security architecture looks like this:

```text
+--------------------------------+
|       Container Application    |
+--------------------------------+
|       Non-Root User            |
+--------------------------------+
|       Linux Capabilities       |
+--------------------------------+
|       Seccomp Profile          |
+--------------------------------+
|       AppArmor / SELinux       |
+--------------------------------+
|       Linux Namespaces         |
+--------------------------------+
|       Control Groups           |
+--------------------------------+
|       Linux Kernel             |
+--------------------------------+
|       Host Operating System    |
+--------------------------------+
```

Each layer addresses a different aspect of security.

For example:

- Namespaces isolate resource visibility.
- cgroups control resource consumption.
- Capabilities restrict privileged operations.
- Seccomp limits available system calls.
- AppArmor and SELinux restrict access to system resources.
- Non-root execution reduces the privileges of application processes.

This layered approach is known as defense in depth.

#### Summary

Linux container isolation depends on several kernel technologies working together.

Namespaces provide isolation for process IDs, networking, filesystems, hostnames, IPC resources, user IDs, cgroup views, and time views.

Control groups manage and account for resource consumption, allowing administrators to control CPU, memory, process counts, and I/O.

Linux capabilities divide traditional root privileges into smaller permissions, allowing containers to operate with fewer privileges.

Seccomp restricts system calls, while AppArmor and SELinux provide additional mandatory access controls.

Docker and other container platforms combine these mechanisms to create isolated and resource-controlled execution environments.

Understanding these technologies is essential for building secure containers, troubleshooting isolation issues, and managing container workloads safely.

**Additional Resources:**

- Linux Namespaces: https://man7.org/linux/man-pages/man7/namespaces.7.html
- Linux cgroups v2: https://docs.kernel.org/admin-guide/cgroup-v2.html
- Linux Capabilities: https://man7.org/linux/man-pages/man7/capabilities.7.html
- Linux Seccomp: https://man7.org/linux/man-pages/man2/seccomp.2.html
- Seccomp BPF Documentation: https://docs.kernel.org/userspace-api/seccomp_filter.html
- AppArmor Documentation: https://apparmor.net/
- SELinux Project: https://github.com/SELinuxProject
- Docker Security: https://docs.docker.com/engine/security/
- Docker Seccomp Profiles: https://docs.docker.com/engine/security/seccomp/
- Docker AppArmor: https://docs.docker.com/engine/security/apparmor/
- Docker Runtime Privileges: https://docs.docker.com/engine/containers/run/

---


## Resource Limits and Container Management

Resource management is an essential part of running containers reliably and securely.

Containers share the host operating system kernel and physical resources. Without proper resource management, a single container can consume excessive CPU time, memory, or other system resources and negatively affect other workloads.

Linux provides resource-management mechanisms such as control groups (cgroups) and resource limits (`ulimits`) to control how processes consume system resources.

Container engines such as Docker expose these mechanisms through configuration options and management commands.

In this section, we will explore how to configure resource limits, manage CPU and memory consumption, apply process limits, and monitor container resource usage.

### Understanding Resource Limits

#### Understanding Resource Limits

Resource limits define the maximum amount of system resources that a process or group of processes can consume.

In container environments, resource limits help prevent individual containers from exhausting shared host resources.

Common resources that can be controlled include:

- CPU time.
- Memory usage.
- Swap memory.
- Number of processes and threads.
- Open file descriptors.
- Block device I/O.
- CPU affinity.
- Other process-level resources.

For example, a container can be configured with a maximum memory allocation of 512 MB and access to approximately one CPU core.

```bash
docker run -d \
    --name limited-app \
    --memory=512m \
    --cpus=1 \
    alpine \
    sleep infinity
```

This prevents the container from consuming unlimited memory or CPU time under the configured limits.

#### Understanding Why Resource Limits Are Important

Resource limits provide several benefits:

**Preventing Resource Exhaustion**

A container running an uncontrolled application may consume all available memory or CPU resources.

Limits help prevent one workload from negatively affecting the entire system.

**Improving Resource Isolation**

Different containers can receive different resource allocations according to their requirements.

For example, a database container may need more memory than a lightweight monitoring container.

**Improving System Stability**

Memory and process limits help protect the host from workloads that create excessive processes or consume too much memory.

**Supporting Predictable Performance**

CPU limits and CPU affinity can help administrators control how workloads use available processing capacity.

**Supporting Multi-Tenant Environments**

When multiple applications share a host, resource limits help prevent one workload from monopolizing shared resources.

#### Understanding cgroups and Resource Limits

Linux Control Groups (cgroups) provide the kernel-level mechanisms used to organize processes and manage their resource consumption.

Container engines use cgroups to configure resource constraints for containers.

The most common resource controllers include:

| Controller | Purpose |
|---|---|
| CPU | Controls CPU time and scheduling allocation. |
| Memory | Limits and accounts for memory consumption. |
| PIDs | Limits the number of processes and tasks. |
| I/O | Controls and accounts for block device I/O. |
| CPUSet | Restricts workloads to selected CPU cores and memory nodes. |

On modern Linux systems, cgroups v2 provides a unified hierarchy.

Check the cgroup filesystem type:

```bash
stat -fc %T /sys/fs/cgroup
```

Typical cgroups v2 output:

```text
cgroup2fs
```

Inspect available controllers:

```bash
cat /sys/fs/cgroup/cgroup.controllers
```

Inspect the current process's cgroup membership:

```bash
cat /proc/self/cgroup
```

Resource limits configured by Docker are translated into cgroup settings by the container runtime.

#### Understanding Resource Reservations and Limits

A resource limit defines an upper boundary on resource consumption.

A reservation represents a resource allocation or scheduling preference, depending on the resource and container platform.

In Docker, memory reservations and memory limits have different meanings.

For example:

```bash
docker run -d \
    --name memory-app \
    --memory=1g \
    --memory-reservation=512m \
    alpine \
    sleep infinity
```

In this example:

- `--memory=1g` sets the container's memory limit.
- `--memory-reservation=512m` configures a softer memory reservation target.

A reservation is not equivalent to a guaranteed physical memory allocation.

The kernel may reclaim memory or apply pressure according to system conditions.

CPU shares and weights are also relative scheduling preferences, not fixed CPU reservations.

#### Understanding Hard and Soft Limits

Resource limits can have different enforcement behaviors.

**Hard Limits**

A hard limit establishes a maximum that a workload cannot normally exceed.

For example:

```bash
docker run -d \
    --name hard-memory-limit \
    --memory=512m \
    alpine \
    sleep infinity
```

The container is restricted by a 512 MB memory limit.

**Soft Limits**

Some resource controls influence reclaim behavior or scheduling without representing an absolute maximum.

For example, Docker's `--memory-reservation` configures a soft memory limit.

The exact behavior depends on the resource controller and kernel implementation.

#### Understanding Docker Resource Options

Docker provides several options for controlling container resources.

| Option | Purpose |
|---|---|
| `--cpus` | Sets a CPU quota expressed as a number of CPUs. |
| `--cpu-shares` | Sets relative CPU scheduling weight. |
| `--cpu-quota` | Sets the CPU bandwidth quota. |
| `--cpu-period` | Sets the CPU bandwidth period. |
| `--cpuset-cpus` | Restricts CPU core placement. |
| `--memory` | Sets the memory limit. |
| `--memory-reservation` | Sets a soft memory reservation. |
| `--memory-swap` | Configures the combined memory and swap allowance. |
| `--memory-swappiness` | Controls the kernel's tendency to swap memory where supported. |
| `--pids-limit` | Sets the maximum number of tasks in the container's cgroup. |
| `--device-read-bps` | Limits block device read bandwidth. |
| `--device-write-bps` | Limits block device write bandwidth. |
| `--device-read-iops` | Limits block device read operations per second. |
| `--device-write-iops` | Limits block device write operations per second. |

Not every option is supported in every environment. Availability depends on the Linux kernel, cgroup version, storage configuration, and Docker runtime.

### Managing CPU Resources

#### Understanding CPU Resource Management

The CPU is responsible for executing application instructions and processing workloads.

When multiple containers share a host, they compete for available CPU time.

Without appropriate resource controls, a CPU-intensive container may consume a disproportionate amount of processing capacity.

Linux cgroups provide CPU resource-management mechanisms that allow container engines to control CPU scheduling and bandwidth.

Docker exposes these mechanisms through CPU-related options.

#### Inspecting Available CPU Resources

Before configuring CPU limits, inspect the host's available processors.

Display CPU information:

```bash
lscpu
```

Display the number of available processing units:

```bash
nproc
```

Inspect CPU usage:

```bash
top
```

Alternatively:

```bash
htop
```

Display per-CPU statistics:

```bash
mpstat -P ALL 1
```

The `mpstat` command is provided by the `sysstat` package on many distributions.

Inspect Docker's CPU configuration:

```bash
docker info
```

The host's total CPU count does not necessarily represent the CPU capacity available to every container. CPU affinity, parent cgroups, quotas, and other restrictions can reduce the effective capacity.

#### Limiting CPU Usage with --cpus

Docker provides the `--cpus` option to limit CPU bandwidth.

For example:

```bash
docker run -d \
    --name cpu-limited \
    --cpus=1 \
    alpine \
    sleep infinity
```

This configures the container to use approximately one CPU's worth of processing time.

Limit a container to half a CPU:

```bash
docker run -d \
    --name half-cpu \
    --cpus=0.5 \
    alpine \
    sleep infinity
```

Limit a container to two CPUs:

```bash
docker run -d \
    --name two-cpus \
    --cpus=2 \
    alpine \
    sleep infinity
```

CPU limits control CPU bandwidth. They do not necessarily pin the container to specific physical or logical cores.

#### Understanding CPU Quota and Period

Docker also supports explicit CPU quota and period configuration.

The CPU period defines the scheduling interval.

The CPU quota defines how much CPU time the container can consume during that interval.

For example:

```bash
docker run -d \
    --name cpu-quota \
    --cpu-period=100000 \
    --cpu-quota=50000 \
    alpine \
    sleep infinity
```

In this example:

- CPU period: 100,000 microseconds.
- CPU quota: 50,000 microseconds.
- Allowed CPU time: 50 milliseconds per 100-millisecond period.

This represents approximately half of one CPU.

The relationship is:

```text
CPU Capacity = CPU Quota / CPU Period
```

For example:

```text
50000 / 100000 = 0.5 CPU
```

Inspect CPU configuration:

```bash
docker inspect \
    --format '{{.HostConfig.CpuQuota}}' \
    cpu-quota
```

```bash
docker inspect \
    --format '{{.HostConfig.CpuPeriod}}' \
    cpu-quota
```

#### Managing CPU Shares

CPU shares define the relative scheduling weight of a container when CPU resources are contested.

Docker uses the `--cpu-shares` option.

Example:

```bash
docker run -d \
    --name high-priority \
    --cpu-shares=1024 \
    alpine \
    sleep infinity
```

Create another container with a lower weight:

```bash
docker run -d \
    --name low-priority \
    --cpu-shares=512 \
    alpine \
    sleep infinity
```

When both containers compete for CPU resources, the first container has a higher relative scheduling weight.

However, CPU shares do not guarantee a fixed percentage of CPU usage.

If the host has sufficient available CPU capacity, both containers may use more CPU than their relative weights would suggest.

#### Restricting Containers to Specific CPU Cores

CPU affinity determines which CPU cores a process is allowed to execute on.

Docker supports CPU affinity through `--cpuset-cpus`.

Restrict a container to CPU core 0:

```bash
docker run -d \
    --name cpu-core-0 \
    --cpuset-cpus="0" \
    alpine \
    sleep infinity
```

Restrict a container to CPU cores 0 and 1:

```bash
docker run -d \
    --name cpu-core-01 \
    --cpuset-cpus="0,1" \
    alpine \
    sleep infinity
```

Specify a range:

```bash
docker run -d \
    --name cpu-range \
    --cpuset-cpus="0-3" \
    alpine \
    sleep infinity
```

Inspect the configured CPU set:

```bash
docker inspect \
    --format '{{.HostConfig.CpusetCpus}}' \
    cpu-core-01
```

CPU affinity is useful for:

- CPU-intensive applications.
- Performance-sensitive workloads.
- Workloads requiring predictable processor placement.
- Specialized application benchmarking.

However, restricting CPU affinity too aggressively can reduce scheduling flexibility and cause performance problems.

#### Monitoring CPU Usage

Docker provides the `docker stats` command to monitor CPU usage.

Display resource statistics:

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats cpu-limited
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Display CPU usage and memory usage:

```bash
docker stats --format \
    "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

Example output:

```text
NAME          CPU %     MEM USAGE / LIMIT
cpu-limited   45.20%    20MiB / 512MiB
half-cpu      25.10%    18MiB / 512MiB
```

The values are illustrative.

Docker's CPU percentage is a measurement of usage relative to the host's available CPU capacity and is not necessarily a percentage of the container's configured quota.

Inspect cgroup CPU statistics on a cgroups v2 system:

```bash
cat /sys/fs/cgroup/cpu.stat
```

Important fields may include:

- `usage_usec`: Total CPU time consumed.
- `user_usec`: CPU time spent in user mode.
- `system_usec`: CPU time spent in kernel mode.
- `nr_periods`: Number of elapsed CPU periods.
- `nr_throttled`: Number of throttled periods.
- `throttled_usec`: Total throttled time.

These statistics help identify CPU throttling.

#### Updating CPU Limits of Running Containers

Docker supports updating certain resource constraints for running containers.

For example:

```bash
docker update \
    --cpus=2 \
    cpu-limited
```

Change the CPU shares:

```bash
docker update \
    --cpu-shares=1024 \
    cpu-limited
```

Update CPU affinity:

```bash
docker update \
    --cpuset-cpus="0,1" \
    cpu-limited
```

Inspect the updated configuration:

```bash
docker inspect \
    --format '{{.HostConfig.NanoCpus}}' \
    cpu-limited
```

Not every resource setting can be changed dynamically on every Docker version or platform.

### Managing Memory Resources

#### Understanding Memory Resource Management

Memory is one of the most important resources to control in container environments.

Applications use memory for:

- Application data.
- Runtime heaps.
- Caches.
- Buffers.
- Shared libraries.
- Process stacks.
- Temporary allocations.

Because containers share the host's physical memory, uncontrolled memory consumption can affect the entire system.

Linux cgroups provide memory accounting and limits that allow container runtimes to control memory usage.

#### Inspecting Host Memory

Before configuring container memory limits, inspect the host's available memory.

Display memory information:

```bash
free -h
```

Display detailed memory statistics:

```bash
cat /proc/meminfo
```

Monitor memory usage:

```bash
top
```

Alternatively:

```bash
htop
```

Display memory usage by Docker containers:

```bash
docker stats
```

These commands help determine the amount of memory available for container workloads.

#### Setting Memory Limits

Docker uses the `--memory` option to configure a container's memory limit.

For example:

```bash
docker run -d \
    --name memory-limited \
    --memory=512m \
    alpine \
    sleep infinity
```

The container is restricted to a memory limit of 512 MB.

You can also specify other sizes:

```bash
docker run -d \
    --name memory-1gb \
    --memory=1g \
    alpine \
    sleep infinity
```

Supported units include:

- `b`: Bytes.
- `k`: Kilobytes.
- `m`: Megabytes.
- `g`: Gigabytes.

Docker interprets these values as binary-scaled units.

Inspect the configured memory limit:

```bash
docker inspect \
    --format '{{.HostConfig.Memory}}' \
    memory-limited
```

The output is expressed in bytes.

#### Understanding Memory Reservation

Docker supports `--memory-reservation` to configure a soft memory reservation target.

Example:

```bash
docker run -d \
    --name reserved-memory \
    --memory=1g \
    --memory-reservation=512m \
    alpine \
    sleep infinity
```

This configuration establishes:

- A maximum memory limit of 1 GB.
- A soft reservation target of 512 MB.

The soft reservation influences memory reclaim behavior under pressure.

It does not reserve 512 MB of physical RAM exclusively for the container.

The hard limit remains the upper memory boundary.

#### Understanding Memory and Swap Limits

Swap is disk-backed memory used when the kernel moves memory pages out of physical RAM.

Docker provides the `--memory-swap` option to configure the combined memory and swap allowance.

Example:

```bash
docker run -d \
    --name memory-swap \
    --memory=512m \
    --memory-swap=1g \
    alpine \
    sleep infinity
```

In the common Docker configuration, this means:

- Maximum memory: 512 MB.
- Combined memory and swap allowance: 1 GB.
- Potential additional swap allowance: approximately 512 MB.

If `--memory-swap` is set to the same value as `--memory`, the container is configured with no additional swap allowance.

For example:

```bash
docker run -d \
    --name no-swap \
    --memory=512m \
    --memory-swap=512m \
    alpine \
    sleep infinity
```

The exact behavior depends on host swap availability and kernel support.

#### Managing Memory Swappiness

Swappiness influences how aggressively the Linux kernel uses swap.

Docker provides the `--memory-swappiness` option on supported Linux environments.

Example:

```bash
docker run -d \
    --name swappiness-app \
    --memory=512m \
    --memory-swappiness=10 \
    alpine \
    sleep infinity
```

The value ranges from 0 to 100.

A lower value generally makes the kernel less inclined to swap anonymous memory.

A higher value makes it more inclined to use swap.

This setting does not disable all swapping and should not be confused with a memory limit.

#### Understanding the OOM Killer

The Out-Of-Memory (OOM) killer is a Linux kernel mechanism that terminates processes when memory cannot be reclaimed sufficiently.

In container environments, exceeding a memory cgroup limit can trigger an OOM event affecting processes in that cgroup.

For example:

```bash
docker run -d \
    --name oom-test \
    --memory=64m \
    alpine \
    sleep infinity
```

If a container process exceeds its effective memory allowance, it may be terminated by the kernel.

Inspect the container state:

```bash
docker inspect \
    --format '{{.State.OOMKilled}}' \
    oom-test
```

Inspect the exit code:

```bash
docker inspect \
    --format '{{.State.ExitCode}}' \
    oom-test
```

Check kernel logs:

```bash
sudo journalctl -k | grep -i oom
```

Or:

```bash
sudo dmesg | grep -i -E 'oom|killed process'
```

**Important:** An exit code of 137 indicates termination by SIGKILL in the usual shell/container interpretation, but it does not prove that an OOM event occurred. Inspect `.State.OOMKilled` and kernel logs to investigate the actual cause.

#### Understanding OOM Score and OOM Protection

Linux uses OOM scoring to help determine which processes should be terminated during memory exhaustion.

The `/proc` filesystem exposes OOM-related information.

Inspect the OOM score:

```bash
cat /proc/self/oom_score
```

Inspect the adjustment value:

```bash
cat /proc/self/oom_score_adj
```

The OOM adjustment value influences the likelihood that a process will be selected by the OOM killer.

Docker also supports:

```bash
docker run -d \
    --name oom-priority \
    --oom-score-adj=500 \
    alpine \
    sleep infinity
```

A higher adjustment generally makes a process more likely to be selected by the global OOM killer.

Docker provides an additional option:

```bash
--oom-kill-disable
```

This option disables the container's OOM killer behavior under supported configurations.

It should be used with extreme caution because preventing the kernel from killing memory-consuming processes can increase the risk of host-wide memory exhaustion.

Do not use it as a substitute for correct memory sizing.

#### Monitoring Memory Usage

Monitor all running containers:

```bash
docker stats
```

Monitor one container:

```bash
docker stats memory-limited
```

Display memory usage without continuous updates:

```bash
docker stats --no-stream
```

Inspect the container's memory configuration:

```bash
docker inspect \
    --format '{{.HostConfig.Memory}}' \
    memory-limited
```

On cgroups v2 systems, inspect memory accounting:

```bash
cat /sys/fs/cgroup/memory.current
```

Inspect the memory maximum:

```bash
cat /sys/fs/cgroup/memory.max
```

Inspect memory events:

```bash
cat /sys/fs/cgroup/memory.events
```

Inspect detailed memory statistics:

```bash
cat /sys/fs/cgroup/memory.stat
```

For a specific container, first identify its cgroup path:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' memory-limited)

cat "/proc/$PID/cgroup"
```

Use the reported unified cgroup path to locate the corresponding files under `/sys/fs/cgroup/`.

#### Updating Memory Limits

Docker allows certain memory settings to be updated for running containers.

For example:

```bash
docker update \
    --memory=1g \
    memory-limited
```

Update the memory limit and swap allowance:

```bash
docker update \
    --memory=1g \
    --memory-swap=2g \
    memory-limited
```

Inspect the updated configuration:

```bash
docker inspect \
    --format '{{.HostConfig.Memory}}' \
    memory-limited
```

Reducing a memory limit below a container's current memory usage may cause memory pressure or OOM termination.

Always consider the workload's current state before changing memory constraints.

### Managing Process Limits with ulimits

#### Understanding ulimits

`ulimit` is a shell built-in command used to inspect and configure resource limits for the current shell and processes created from it.

These limits are based on the Linux `getrlimit()` and `setrlimit()` interfaces.

They control per-process resources rather than providing the same group-level resource management as cgroups.

Common resource limits include:

- Maximum number of open file descriptors.
- Maximum number of processes or threads.
- Maximum stack size.
- Maximum file size.
- Maximum core dump size.
- Maximum virtual memory.
- Maximum CPU time.
- Maximum locked memory.

The distinction is important:

- cgroups manage resource consumption across a group of processes.
- ulimits configure per-process resource ceilings that can be inherited by child processes.

#### Understanding Soft and Hard Limits

Linux resource limits commonly have two values:

**Soft Limit**

The soft limit is the current limit enforced for the process.

An unprivileged process can usually raise its soft limit up to its hard limit.

**Hard Limit**

The hard limit is the maximum value to which the soft limit can be raised without additional privilege.

An unprivileged process cannot normally increase its hard limit.

For example:

```bash
ulimit -Sn
```

Displays the soft limit for open file descriptors.

```bash
ulimit -Hn
```

Displays the hard limit for open file descriptors.

Display all limits:

```bash
ulimit -a
```

#### Inspecting Common ulimit Values

The following commands inspect common resource limits.

| Command | Description |
|---|---|
| `ulimit -n` | Maximum number of open file descriptors. |
| `ulimit -u` | Maximum number of processes or tasks for the user. |
| `ulimit -s` | Maximum stack size. |
| `ulimit -c` | Maximum core file size. |
| `ulimit -f` | Maximum file size. |
| `ulimit -v` | Maximum virtual memory size. |
| `ulimit -t` | Maximum CPU time. |
| `ulimit -l` | Maximum locked memory. |
| `ulimit -a` | Displays all supported limits. |

The exact units and supported resources depend on the shell and operating system.

#### Setting ulimit Values

The general syntax is:

```bash
ulimit [options] [limit]
```

Set the maximum number of open file descriptors:

```bash
ulimit -n 4096
```

Set the maximum stack size:

```bash
ulimit -s 8192
```

Set the maximum core dump size:

```bash
ulimit -c 0
```

Set the maximum file size:

```bash
ulimit -f 102400
```

The `-f` value is generally expressed in blocks of 512 bytes on Linux shells.

Display the updated values:

```bash
ulimit -a
```

These changes affect the current shell and its subsequently created child processes.

They do not automatically modify unrelated running processes or the entire system.

#### Understanding Open File Descriptors

A file descriptor is a small integer used by a process to refer to an open resource.

File descriptors can represent:

- Regular files.
- Directories.
- Network sockets.
- Pipes.
- Devices.
- Other supported kernel objects.

Every process normally starts with three standard file descriptors:

| Descriptor | Name | Purpose |
|---|---|---|
| 0 | stdin | Standard input. |
| 1 | stdout | Standard output. |
| 2 | stderr | Standard error. |

Applications that handle many network connections or open files may require higher file descriptor limits.

Inspect the current shell's limit:

```bash
ulimit -n
```

Inspect the limits of a running process:

```bash
cat /proc/PID/limits
```

Replace `PID` with the process ID.

Inspect open file descriptors:

```bash
ls -l /proc/PID/fd/
```

Count them:

```bash
ls /proc/PID/fd/ | wc -l
```

You can also use:

```bash
lsof -p PID
```

The `lsof` command displays files and other resources opened by a process.

#### Understanding the nproc Limit

The `nproc` resource limit controls the maximum number of processes or tasks available to a user or process context, depending on the underlying resource-limit implementation.

Inspect the current limit:

```bash
ulimit -u
```

Set a new limit:

```bash
ulimit -u 1024
```

This can help prevent users or workloads from creating an excessive number of processes and threads.

However, cgroups' PIDs controller provides a more direct way to constrain the total number of tasks in a container.

For example:

```bash
docker run -d \
    --name process-limit \
    --pids-limit=100 \
    alpine \
    sleep infinity
```

The cgroup PIDs controller applies a limit to the container's task group.

#### Understanding ulimits Inside Docker Containers

Docker supports configuring process resource limits through the `--ulimit` option.

The general syntax is:

```bash
--ulimit RESOURCE=SOFT:HARD
```

For example, set the open file descriptor limit:

```bash
docker run -d \
    --name file-limit \
    --ulimit nofile=1024:2048 \
    alpine \
    sleep infinity
```

In this example:

- Soft limit: 1024.
- Hard limit: 2048.

Inspect the container's process limits:

```bash
docker exec file-limit sh -c \
    'cat /proc/1/limits'
```

Inspect the open file descriptor limit:

```bash
docker exec file-limit sh -c \
    'ulimit -n'
```

Set the process limit:

```bash
docker run -d \
    --name process-ulimit \
    --ulimit nproc=512:1024 \
    alpine \
    sleep infinity
```

Set the stack size:

```bash
docker run -d \
    --name stack-limit \
    --ulimit stack=8388608:8388608 \
    alpine \
    sleep infinity
```

The exact limits available depend on the kernel, runtime, security configuration, and host-level restrictions.

#### Understanding Docker's Default ulimits

Docker can apply default ulimits to containers through daemon configuration.

The Docker daemon configuration file is commonly located at:

```text
/etc/docker/daemon.json
```

Example configuration:

```json
{
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 65536,
      "Soft": 65536
    }
  }
}
```

This configures a default open file descriptor limit for containers unless overridden.

After changing daemon configuration, validate the JSON and restart the Docker daemon during an appropriate maintenance window:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

```bash
sudo systemctl restart docker
```

**Important:** Restarting Docker can affect running workloads depending on daemon configuration and live-restore behavior. Plan configuration changes carefully.

#### Configuring Persistent ulimits with PAM

Linux distributions commonly use PAM limits configuration to apply resource limits to user sessions.

The main configuration file is:

```text
/etc/security/limits.conf
```

Additional configuration files may be located under:

```text
/etc/security/limits.d/
```

Example:

```text
* soft nofile 4096
* hard nofile 8192
```

This configures open file descriptor limits for matching users.

Another example:

```text
appuser soft nproc 1024
appuser hard nproc 2048
```

This configures process limits for a specific user.

The general format is:

```text
<domain> <type> <item> <value>
```

Where:

- `domain`: User, group, or wildcard.
- `type`: `soft`, `hard`, or `-`.
- `item`: Resource being configured.
- `value`: Configured limit.

**Important:** PAM limits apply to sessions using the relevant PAM configuration. They do not automatically configure every system service.

Systemd-managed services can use their own resource-limit directives.

#### Managing Limits with systemd

Systemd supports resource-limit configuration for services.

For example, a service can have an open file descriptor limit configured using:

```ini
[Service]
LimitNOFILE=65536
```

Other supported directives include:

```ini
[Service]
LimitNPROC=2048
LimitCORE=0
LimitSTACK=8M
LimitFSIZE=1G
```

These directives configure resource limits for processes launched by the service.

Inspect a service's current configuration:

```bash
systemctl show nginx \
    --property=LimitNOFILE
```

Create a service override:

```bash
sudo systemctl edit nginx
```

Add:

```ini
[Service]
LimitNOFILE=65536
```

Reload systemd configuration:

```bash
sudo systemctl daemon-reload
```

Restart the service when appropriate:

```bash
sudo systemctl restart nginx
```

**Important:** `LimitNPROC` and cgroup PIDs limits are not interchangeable. They use different mechanisms and can have different scopes and behaviors.

### Inspecting Container Resource Usage

#### Understanding Container Resource Monitoring

Resource monitoring helps administrators understand how containers consume host resources.

It is useful for:

- Identifying CPU-intensive workloads.
- Detecting memory leaks.
- Investigating OOM events.
- Finding excessive process creation.
- Identifying I/O bottlenecks.
- Evaluating resource allocation.
- Troubleshooting performance problems.

Docker provides several commands for inspecting container configuration and monitoring resource usage.

#### Monitoring Resources with docker stats

The `docker stats` command provides real-time resource statistics for running containers.

Display all running containers:

```bash
docker stats
```

Example output:

```text
CONTAINER ID   NAME          CPU %   MEM USAGE / LIMIT   MEM %
a1b2c3d4e5f6   web-app       12.5%   120MiB / 512MiB    23.4%
b2c3d4e5f6a1   database      35.2%   650MiB / 1GiB      63.5%
```

The output contains several important fields:

| Field | Description |
|---|---|
| CONTAINER ID | Container identifier. |
| NAME | Container name. |
| CPU % | CPU utilization. |
| MEM USAGE / LIMIT | Current memory usage and memory limit. |
| MEM % | Memory usage relative to the displayed limit. |
| NET I/O | Network data received and transmitted. |
| BLOCK I/O | Block device data read and written. |
| PIDS | Number of processes and tasks reported for the container. |

Display statistics for one container:

```bash
docker stats web-app
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Display selected fields:

```bash
docker stats --format \
    "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}"
```

The displayed statistics are measurements, not guaranteed performance indicators. Interpret them together with host-level monitoring and application metrics.

#### Inspecting Container Configuration

The `docker inspect` command displays detailed information about a container.

Example:

```bash
docker inspect web-app
```

Inspect memory configuration:

```bash
docker inspect \
    --format '{{.HostConfig.Memory}}' \
    web-app
```

Inspect CPU quota:

```bash
docker inspect \
    --format '{{.HostConfig.CpuQuota}}' \
    web-app
```

Inspect CPU shares:

```bash
docker inspect \
    --format '{{.HostConfig.CpuShares}}' \
    web-app
```

Inspect the PIDs limit:

```bash
docker inspect \
    --format '{{.HostConfig.PidsLimit}}' \
    web-app
```

Inspect configured ulimits:

```bash
docker inspect \
    --format '{{json .HostConfig.Ulimits}}' \
    web-app
```

Inspect the container's host PID:

```bash
docker inspect \
    --format '{{.State.Pid}}' \
    web-app
```

These commands help verify whether the expected resource configuration was applied.

#### Monitoring Processes Inside Containers

The `docker top` command displays processes running inside a container.

Example:

```bash
docker top web-app
```

Display processes with additional columns:

```bash
docker top web-app -eo pid,ppid,user,%cpu,%mem,command
```

The displayed PIDs are generally host process IDs.

To inspect a process from inside the container:

```bash
docker exec web-app ps aux
```

The availability of `ps` depends on the container image.

Minimal images such as Alpine may require installing additional diagnostic tools.

#### Monitoring Resource Usage with cgroups

Cgroups expose detailed resource accounting through the `/sys/fs/cgroup` hierarchy.

On cgroups v2 systems, useful files include:

| File | Information |
|---|---|
| `cpu.stat` | CPU usage and throttling statistics. |
| `cpu.max` | CPU quota and period. |
| `memory.current` | Current memory usage. |
| `memory.max` | Maximum memory allowance. |
| `memory.events` | Memory pressure and limit events. |
| `memory.stat` | Detailed memory accounting. |
| `pids.current` | Current task count. |
| `pids.max` | Maximum task count. |
| `io.stat` | Block I/O statistics. |

Inspect the cgroup membership of a container's main process:

```bash
PID=$(docker inspect \
    --format '{{.State.Pid}}' web-app)

cat "/proc/$PID/cgroup"
```

For cgroups v2, the output typically contains a unified hierarchy entry:

```text
0::/system.slice/docker-<container-id>.scope
```

The exact path depends on the Docker configuration and cgroup driver.

Use the reported path to locate the corresponding directory under:

```text
/sys/fs/cgroup/
```

For example, inspect memory usage:

```bash
cat /sys/fs/cgroup/system.slice/docker-<container-id>.scope/memory.current
```

Inspect CPU statistics:

```bash
cat /sys/fs/cgroup/system.slice/docker-<container-id>.scope/cpu.stat
```

Inspect process count:

```bash
cat /sys/fs/cgroup/system.slice/docker-<container-id>.scope/pids.current
```

Replace the example path with the actual cgroup path discovered on your system.

**Important:** Cgroup paths differ between systemd and cgroupfs drivers. Do not assume that every Docker host uses the same directory structure.

#### Understanding Docker Resource Usage and Host Resource Usage

Container resource usage should be evaluated alongside host resource usage.

For example, inspect host CPU usage:

```bash
top
```

Inspect host memory:

```bash
free -h
```

Inspect disk usage:

```bash
df -h
```

Inspect disk I/O:

```bash
iostat -xz 1
```

Inspect network interfaces:

```bash
ip -s link
```

A container may show low CPU usage while the host is experiencing high CPU consumption from other processes.

Similarly, a container's memory usage does not represent all memory consumed by the host's kernel, filesystem cache, or unrelated workloads.

#### Creating a Resource Monitoring Script

A simple Bash script can display the resource usage of running Docker containers.

Create a file:

```bash
nano container-monitor.sh
```

Add the following content:

```bash
#!/bin/bash

set -euo pipefail

echo "======================================"
echo "       Docker Resource Monitor"
echo "======================================"

echo
echo "Host Memory:"
free -h

echo
echo "Host CPU Information:"
nproc

echo
echo "Running Containers:"
docker ps --format "table {{.Names}}\t{{.Status}}"

echo
echo "Container Resource Usage:"
docker stats --no-stream \
    --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}"

echo
echo "======================================"
echo "       Monitoring Completed"
echo "======================================"
```

Make it executable:

```bash
chmod +x container-monitor.sh
```

Run it:

```bash
./container-monitor.sh
```

The script displays:

- Host memory information.
- Available processing units.
- Running containers.
- CPU usage.
- Memory usage.
- Container process counts.

It provides a basic overview and can be extended with logging, alerts, or periodic execution.

#### Understanding Resource Monitoring Best Practices

1. Monitor CPU and memory usage regularly.
2. Set resource limits according to application requirements.
3. Avoid allocating more resources than the host can reasonably support.
4. Monitor memory pressure and OOM events.
5. Use PIDs limits to reduce uncontrolled process creation.
6. Monitor CPU throttling when investigating performance issues.
7. Compare container statistics with host-level metrics.
8. Review I/O statistics for storage-intensive applications.
9. Use application-level monitoring alongside Docker statistics.
10. Reevaluate resource limits as workloads change.

#### Summary

Resource management is essential for maintaining reliable container environments.

Cgroups provide kernel-level resource control for CPU, memory, process counts, and I/O.

Docker exposes these controls through options such as `--cpus`, `--memory`, `--cpuset-cpus`, and `--pids-limit`.

The `ulimit` mechanism configures per-process resource limits, including open file descriptors, process limits, and stack size.

Docker supports configuring these limits through `--ulimit`, while PAM and systemd provide additional mechanisms for managing limits outside container workloads.

Finally, tools such as `docker stats`, `docker inspect`, `docker top`, and cgroup statistics help administrators monitor resource consumption and investigate performance problems.

**Additional Resources:**

- Docker Resource Constraints: https://docs.docker.com/engine/containers/resource_constraints/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/container/run/
- Docker Stats: https://docs.docker.com/reference/cli/docker/container/stats/
- Linux cgroups v2: https://docs.kernel.org/admin-guide/cgroup-v2.html
- Linux Resource Limits: https://man7.org/linux/man-pages/man2/getrlimit.2.html
- Bash ulimit: https://www.gnu.org/software/bash/manual/bash.html
- systemd Resource Control: https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html
- Linux proc Limits: https://man7.org/linux/man-pages/man5/proc_pid_limits.5.html

---


## Docker Compose

Docker Compose is a tool for defining, configuring, and managing multi-container Docker applications.

Instead of manually creating and managing each container with separate Docker commands, Docker Compose allows developers and administrators to describe an entire application stack in a single YAML configuration file.

A Compose application can include multiple services, networks, volumes, environment variables, health checks, and other configuration options.

For example, a web application may require:

- A web server running Nginx.
- An application service running Python or Node.js.
- A database running PostgreSQL or MySQL.
- A Redis service for caching.
- Persistent storage for application data.

Docker Compose makes it possible to define and manage these components together.

### Understanding Docker Compose

#### What Is Docker Compose?

Docker Compose is a tool that simplifies the management of multi-container applications.

It uses YAML files to describe the desired application configuration.

Instead of running multiple commands such as:

```bash
docker network create app-network

docker volume create db-data

docker run -d \
    --name database \
    --network app-network \
    -v db-data:/var/lib/postgresql/data \
    -e POSTGRES_PASSWORD=secret \
    postgres

docker run -d \
    --name web \
    --network app-network \
    -p 8080:80 \
    nginx
```

You can define the same application structure in a Compose file.

```yaml
services:
  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - db-data:/var/lib/postgresql/data

  web:
    image: nginx
    ports:
      - "8080:80"

volumes:
  db-data:
```

Then start the application using:

```bash
docker compose up -d
```

Docker Compose automatically creates the required containers, networks, and volumes according to the configuration.

**Important:** Compose is declarative. You describe the desired application state, and Compose uses the Docker Engine API to create or update the required resources.

#### Understanding Docker Compose Architecture

Docker Compose works with Docker Engine to manage application components.

Its main components include:

| Component | Description |
|---|---|
| Compose CLI | Provides commands for managing Compose applications. |
| Compose File | Defines services, networks, volumes, and configurations. |
| Docker Engine | Creates and manages containers and other resources. |
| Services | Define the application's containerized components. |
| Networks | Enable communication between services. |
| Volumes | Provide persistent storage for container data. |

A simplified architecture looks like this:

```text
+--------------------------------------+
|          Docker Compose CLI          |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|          compose.yaml                |
|                                      |
|  Services                            |
|  Networks                            |
|  Volumes                             |
|  Configurations                      |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|             Docker Engine            |
+--------------------------------------+
          |             |             |
          v             v             v
     +---------+   +---------+   +---------+
     | Web     |   | App     |   | Database|
     | Service |   | Service |   | Service |
     +---------+   +---------+   +---------+
          |             |             |
          +-------------+-------------+
                        |
                   Docker Network
```

Compose coordinates the lifecycle of the services while Docker Engine manages the underlying containers.

#### Understanding Docker Compose Versions

Docker Compose has evolved through different implementations.

**Docker Compose V1**

The original implementation used the standalone `docker-compose` command.

Example:

```bash
docker-compose up -d
```

Compose V1 used Python and is no longer maintained.

**Docker Compose V2**

Compose V2 is integrated into the Docker CLI as a plugin.

It uses the following command format:

```bash
docker compose up -d
```

The space between `docker` and `compose` is intentional.

Modern Docker installations generally use Compose V2.

Check the installed version:

```bash
docker compose version
```

Inspect available Compose commands:

```bash
docker compose --help
```

Throughout this documentation, the modern `docker compose` syntax is used.

#### Installing Docker Compose

Docker Compose V2 is commonly installed as a Docker CLI plugin.

On many Linux systems, installing Docker's Compose plugin can be done using the package manager.

On Ubuntu or Debian:

```bash
sudo apt update

sudo apt install docker-compose-plugin
```

On Fedora:

```bash
sudo dnf install docker-compose-plugin
```

Package availability depends on the configured repositories and Docker installation method.

Verify the installation:

```bash
docker compose version
```

If Docker Compose is unavailable, check the installed Docker CLI plugins:

```bash
docker info
```

You can also inspect the plugin directory:

```bash
docker info --format '{{json .ClientInfo.Plugins}}'
```

#### Understanding Compose Projects

A Compose project represents an application managed by a Compose file.

A project usually contains:

- One or more services.
- One or more networks.
- Zero or more named volumes.
- Service-specific configurations.

For example, consider a project named `myapp`:

```text
myapp/
|
+---- compose.yaml
|
+---- Dockerfile
|
+---- app/
|       |
|       +---- main.py
|
+---- nginx/
|       |
|       +---- nginx.conf
|
+---- database/
        |
        +---- init.sql
```

Start the project:

```bash
docker compose up -d
```

Compose normally uses the project directory name as the default project name.

You can specify a different project name:

```bash
docker compose -p production up -d
```

The project name helps distinguish resources belonging to different Compose applications.

For example, resources may receive names similar to:

```text
production-web-1
production-database-1
production_default
```

Exact resource names depend on the Compose configuration and naming rules.

#### Understanding the Compose File

The default Compose configuration filename is commonly:

```text
compose.yaml
```

Other supported names include:

```text
compose.yml
docker-compose.yaml
docker-compose.yml
```

A basic Compose file looks like this:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example
```

The main sections include:

| Section | Purpose |
|---|---|
| `services` | Defines application services. |
| `networks` | Defines custom networks. |
| `volumes` | Defines named volumes. |
| `configs` | Defines configuration objects. |
| `secrets` | Defines sensitive configuration data. |

Some Compose features depend on the Compose implementation and Docker platform.

The top-level `version` field is obsolete in the modern Compose Specification and is generally unnecessary.

#### Understanding Docker Compose Commands

Docker Compose provides commands for managing application lifecycle and configuration.

| Command | Purpose |
|---|---|
| `docker compose up` | Creates and starts services. |
| `docker compose down` | Stops and removes project containers and networks. |
| `docker compose start` | Starts existing stopped containers. |
| `docker compose stop` | Stops running services. |
| `docker compose restart` | Restarts services. |
| `docker compose ps` | Lists project containers. |
| `docker compose logs` | Displays service logs. |
| `docker compose exec` | Executes a command inside a running service container. |
| `docker compose run` | Creates and runs a one-off service container. |
| `docker compose build` | Builds or rebuilds service images. |
| `docker compose pull` | Downloads service images. |
| `docker compose push` | Pushes service images to registries. |
| `docker compose config` | Validates and renders the Compose configuration. |
| `docker compose images` | Lists images used by services. |
| `docker compose top` | Displays running processes in service containers. |

These commands make it possible to manage an entire application without manually interacting with every container.

### Writing Compose Files

#### Understanding YAML Syntax

Docker Compose configuration files use YAML.

YAML is a human-readable data serialization format commonly used for configuration files.

YAML relies on indentation to represent nested structures.

For example:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

This structure represents:

- A top-level `services` section.
- A service named `web`.
- An image named `nginx`.
- A port mapping from host port 8080 to container port 80.

Important YAML rules include:

1. Use consistent indentation.
2. Spaces are used instead of tabs.
3. Key-value pairs use a colon.
4. Lists use hyphens.
5. Strings can be quoted when necessary.
6. Indentation determines the configuration hierarchy.

Incorrect indentation can cause YAML parsing errors or unexpected configuration behavior.

#### Defining Services

The `services` section defines the containers that make up an application.

Each service has a unique name within the Compose project.

Example:

```yaml
services:
  web:
    image: nginx

  database:
    image: postgres

  cache:
    image: redis
```

This configuration defines three services:

- `web`
- `database`
- `cache`

Each service can have its own image, environment variables, volumes, ports, networks, and other configuration options.

**Important:** A Compose service describes how containers should be created. It is not itself a running container.

#### Specifying Container Images

Use the `image` property to specify the container image.

Example:

```yaml
services:
  web:
    image: nginx:alpine
```

You can specify an exact version:

```yaml
services:
  database:
    image: postgres:16
```

You can also use an image from a private registry:

```yaml
services:
  app:
    image: registry.example.com/myapp:1.0
```

For reproducible deployments, prefer explicitly maintained image versions or immutable image digests rather than relying on a moving `latest` tag.

#### Building Images with Docker Compose

Compose can build images using a Dockerfile.

For example:

```text
myapp/
|
+---- compose.yaml
|
+---- Dockerfile
|
+---- app/
        |
        +---- main.py
```

Compose file:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
```

The `context` specifies the build context directory.

The `dockerfile` property specifies which Dockerfile to use.

Build the image:

```bash
docker compose build
```

Build and start the service:

```bash
docker compose up -d --build
```

You can also define an image name:

```yaml
services:
  app:
    build:
      context: .
    image: myapp:1.0
```

This gives the built image a specific name and tag.

#### Configuring Container Names

The `container_name` property allows you to specify a custom container name.

Example:

```yaml
services:
  web:
    image: nginx
    container_name: my-web-server
```

This creates a container with the specified name.

However, using `container_name` can prevent Compose from scaling that service to multiple containers.

For scalable services, it is generally better to let Compose generate container names automatically.

#### Configuring Port Mapping

The `ports` property publishes container ports to the host.

Example:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

The format is:

```text
HOST_PORT:CONTAINER_PORT
```

This maps host port 8080 to container port 80.

Access the service through:

```text
http://localhost:8080
```

You can also bind the published port to a specific host IP address:

```yaml
services:
  web:
    image: nginx
    ports:
      - "127.0.0.1:8080:80"
```

This restricts publication to the host's loopback interface.

Publishing without a specific host IP commonly binds to all host interfaces, which may expose the service externally depending on host networking and firewall configuration.

**Important:** `expose` and `ports` have different purposes.

Example:

```yaml
services:
  app:
    image: nginx
    expose:
      - "80"
```

`expose` documents or makes the container port available to other connected services, but does not publish it to the host.

#### Configuring Environment Variables

The `environment` property defines environment variables inside a container.

Example:

```yaml
services:
  app:
    image: myapp:1.0
    environment:
      APP_ENV: production
      APP_PORT: 3000
      LOG_LEVEL: info
```

You can also use list syntax:

```yaml
services:
  app:
    image: myapp:1.0
    environment:
      - APP_ENV=production
      - APP_PORT=3000
```

Environment variables are commonly used to configure applications without rebuilding their images.

However, environment variables are not a secure secret-management mechanism.

Avoid placing passwords, API keys, or other sensitive values directly in Compose files committed to source control.

#### Using Environment Files

Docker Compose supports `.env` files for variable interpolation.

Create a file named `.env`:

```env
APP_ENV=production
APP_PORT=8080
DB_NAME=mydatabase
```

Use these variables inside the Compose file:

```yaml
services:
  app:
    image: myapp:1.0
    environment:
      APP_ENV: ${APP_ENV}
      APP_PORT: ${APP_PORT}
```

Compose reads the default project `.env` file for interpolation.

You can also specify an environment file for a service:

```yaml
services:
  app:
    image: myapp:1.0
    env_file:
      - ./app.env
```

The distinction is important:

- `.env` is commonly used for Compose file interpolation.
- `env_file` passes variables from a specified file into the container environment.

An environment file should be protected if it contains sensitive information.

Add sensitive local files to `.gitignore`:

```gitignore
.env
app.env
```

Do not assume `.env` values are automatically injected into every container. They must be referenced or passed through the appropriate service configuration.

#### Configuring Volumes

Volumes allow containers to persist data beyond the lifecycle of an individual container.

Example:

```yaml
services:
  database:
    image: postgres
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

This creates a named volume called `db-data`.

Docker manages the volume and mounts it into the database container.

You can also use bind mounts:

```yaml
services:
  web:
    image: nginx
    volumes:
      - ./html:/usr/share/nginx/html:ro
```

This maps the local `html` directory into the container as read-only.

Common volume formats include:

| Format | Description |
|---|---|
| `volume-name:/container/path` | Named volume. |
| `./local-path:/container/path` | Relative bind mount. |
| `/absolute/path:/container/path` | Absolute bind mount. |
| `./config:/etc/app:ro` | Read-only bind mount. |

Named volumes are generally preferable for application data managed by Docker.

Bind mounts are useful for development, configuration files, and direct access to host files.

#### Configuring Restart Policies

Restart policies determine whether containers should be restarted after stopping or exiting.

Compose supports the `restart` property.

Common values include:

| Policy | Behavior |
|---|---|
| `no` | Does not automatically restart the container. |
| `always` | Always attempts to restart the container. |
| `on-failure` | Restarts when the container exits with a non-zero status. |
| `unless-stopped` | Restarts unless the container has been explicitly stopped. |

Example:

```yaml
services:
  web:
    image: nginx
    restart: unless-stopped
```

Another example:

```yaml
services:
  worker:
    image: myworker:1.0
    restart: on-failure
```

Restart policies help maintain application availability after unexpected container exits.

However, a restart policy is not a complete application recovery strategy.

#### Configuring Health Checks

Health checks allow Docker to determine whether a containerized application is functioning correctly according to a specified command.

Example:

```yaml
services:
  web:
    image: nginx
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

Important properties include:

| Property | Purpose |
|---|---|
| `test` | Command used to check application health. |
| `interval` | Time between health checks. |
| `timeout` | Maximum time allowed for a check. |
| `retries` | Number of consecutive failures before unhealthy status. |
| `start_period` | Initial period during which startup failures receive special treatment. |

The health-check command must exist inside the container image.

For example, a minimal image may not contain `curl`.

Inspect container health:

```bash
docker compose ps
```

Inspect detailed health information:

```bash
docker inspect web-container
```

A container can be running but unhealthy.

**Important:** A health check does not automatically restart an unhealthy container. Restart policies generally react to process exit, not merely to an unhealthy health status.

#### Understanding Service Dependencies

The `depends_on` property defines dependencies between services.

Example:

```yaml
services:
  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example

  app:
    image: myapp:1.0
    depends_on:
      - database
```

This establishes a startup and shutdown dependency relationship.

However, basic `depends_on` does not guarantee that the database is ready to accept connections.

It primarily controls service startup order.

For readiness-aware dependencies, use health checks and the long-form syntax:

```yaml
services:
  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  app:
    image: myapp:1.0
    depends_on:
      database:
        condition: service_healthy
```

Now Compose can wait for the database health check to succeed before starting the dependent application service.

The application should still implement connection retries because dependencies can become unavailable after startup.

#### Understanding Compose File Validation

Before starting an application, validate the Compose configuration.

Run:

```bash
docker compose config
```

This command parses and renders the effective configuration.

Validate quietly:

```bash
docker compose config -q
```

Inspect the services:

```bash
docker compose config --services
```

Inspect the configured volumes:

```bash
docker compose config --volumes
```

This is useful for identifying:

- YAML syntax errors.
- Invalid service properties.
- Missing variable substitutions.
- Configuration conflicts.
- Unexpected merged settings.

Be careful when sharing rendered configuration because interpolated environment variables may reveal sensitive values.

### Managing Multi-Container Applications

#### Understanding Multi-Container Applications

A multi-container application is an application whose components run in separate containers.

Instead of placing an entire application stack in one container, each component is separated according to its responsibility.

For example, a typical web application may contain:

```text
+--------------------------------------+
|             Web Application          |
+--------------------------------------+
|                                      |
|  +-------------+                     |
|  |   Nginx     |                     |
|  | Web Server  |                     |
|  +-------------+                     |
|         |                            |
|         v                            |
|  +-------------+                     |
|  | Application |                     |
|  |   Service   |                     |
|  +-------------+                     |
|         |                            |
|         v                            |
|  +-------------+                     |
|  |  Database   |                     |
|  | PostgreSQL  |                     |
|  +-------------+                     |
|                                      |
+--------------------------------------+
```

Each service can be developed, configured, scaled, and updated independently.

#### Building a Multi-Container Application

Consider a simple application containing:

- Nginx as a web server.
- PostgreSQL as a database.
- Redis as a caching service.

Create a project directory:

```bash
mkdir compose-project

cd compose-project
```

Create a Compose file:

```bash
nano compose.yaml
```

Add the following configuration:

```yaml
services:

  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - app
    networks:
      - frontend

  app:
    image: alpine
    command: ["sh", "-c", "while true; do sleep 3600; done"]
    networks:
      - frontend
      - backend

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
    volumes:
      - database-data:/var/lib/postgresql/data
    networks:
      - backend

  cache:
    image: redis:alpine
    networks:
      - backend

volumes:
  database-data:

networks:
  frontend:
  backend:
```

This configuration defines four services.

The `web` service is connected to the frontend network.

The `app` service connects to both frontend and backend networks.

The database and cache services are connected to the backend network.

The database stores persistent data in a named volume.

The example demonstrates service organization and networking. The application container is intentionally a placeholder rather than a functioning application.

#### Starting a Compose Application

Start all services:

```bash
docker compose up
```

Run services in the background:

```bash
docker compose up -d
```

Build images before starting:

```bash
docker compose up -d --build
```

Pull images before starting:

```bash
docker compose pull
```

Start a specific service and its required dependencies:

```bash
docker compose up -d database
```

Compose creates the required resources and starts the requested services.

#### Listing Compose Services

Display service containers:

```bash
docker compose ps
```

Display all containers, including stopped containers:

```bash
docker compose ps -a
```

List configured services:

```bash
docker compose config --services
```

Display the project name:

```bash
docker compose ls
```

These commands help administrators understand which services belong to a Compose project and their current states.

#### Understanding Service Scaling

Compose supports running multiple container instances of a service.

For example:

```bash
docker compose up -d --scale app=3
```

This requests three instances of the `app` service.

List the resulting containers:

```bash
docker compose ps
```

Scaling is useful for testing distributed workloads and increasing the number of application workers.

However, scaling requires appropriate application architecture.

For example:

- The application should support multiple instances.
- Shared state should be stored outside individual containers.
- Services must be able to handle concurrent requests.
- Traffic distribution may require a load balancer.

Avoid setting a fixed `container_name` for a service that needs to be scaled.

Also, publishing the same fixed host port from multiple replicas can cause port conflicts.

#### Understanding Service Communication

Services in the same Compose network can communicate using service names.

For example, if a service is named `database`, another service can usually connect to it using:

```text
database:5432
```

Example application configuration:

```yaml
services:
  app:
    image: myapp:1.0
    environment:
      DATABASE_HOST: database
      DATABASE_PORT: 5432
    depends_on:
      - database

  database:
    image: postgres:16
```

Compose provides service-name DNS resolution on its networks.

You generally should not use dynamically assigned container IP addresses in application configuration.

Service names provide a more stable discovery mechanism.

#### Understanding Service Startup and Shutdown Order

Compose uses dependency relationships to determine startup and shutdown order.

For example:

```yaml
services:
  database:
    image: postgres:16

  app:
    image: myapp:1.0
    depends_on:
      - database

  web:
    image: nginx:alpine
    depends_on:
      - app
```

The dependency chain is:

```text
database
    |
    v
app
    |
    v
web
```

Services are started according to their dependencies.

When stopping or removing the application, dependent services are generally handled in reverse dependency order.

Remember that startup order does not automatically guarantee application readiness.

Use health checks and readiness-aware dependencies where supported.

#### Understanding Profiles

Compose profiles allow administrators to enable optional services only when needed.

For example:

```yaml
services:
  web:
    image: nginx:alpine

  database:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example

  adminer:
    image: adminer
    ports:
      - "8081:8080"
    profiles:
      - debug
```

The `web` and `database` services are part of the default application.

The `adminer` service is associated with the `debug` profile.

Start the normal application:

```bash
docker compose up -d
```

Start the application with the debug profile:

```bash
docker compose --profile debug up -d
```

Profiles are useful for:

- Development tools.
- Debugging services.
- Optional monitoring components.
- Administrative interfaces.
- Testing environments.

#### Understanding Multiple Compose Files

Compose supports merging multiple configuration files.

This allows administrators to maintain a common base configuration and environment-specific overrides.

For example:

```text
project/
|
+---- compose.yaml
|
+---- compose.dev.yaml
|
+---- compose.prod.yaml
```

Base configuration:

```yaml
services:
  app:
    image: myapp:latest
    environment:
      APP_ENV: development
```

Development override:

```yaml
services:
  app:
    ports:
      - "3000:3000"
    volumes:
      - ./app:/app
```

Production override:

```yaml
services:
  app:
    restart: unless-stopped
    environment:
      APP_ENV: production
```

Start the development configuration:

```bash
docker compose \
    -f compose.yaml \
    -f compose.dev.yaml \
    up -d
```

Start the production configuration:

```bash
docker compose \
    -f compose.yaml \
    -f compose.prod.yaml \
    up -d
```

Later files override or merge with earlier files according to Compose's merge rules.

Relative paths are generally resolved relative to the first Compose file specified.

This approach helps keep common configuration separate from environment-specific settings.

#### Understanding One-Off Containers

The `docker compose run` command starts a one-off container using a service's configuration.

For example:

```bash
docker compose run --rm app sh
```

This creates a temporary container using the `app` service configuration and runs a shell.

Another example:

```bash
docker compose run --rm app python manage.py migrate
```

This is useful for:

- Database migrations.
- Administrative tasks.
- Maintenance commands.
- Running tests.
- Debugging application environments.

The `--rm` option removes the one-off container after it exits.

Unlike `docker compose exec`, `docker compose run` creates a new container rather than executing a command in an already-running service container.

### Managing Compose Services and Networks

#### Managing Compose Services

Compose provides commands for controlling the lifecycle of individual services.

Start all services:

```bash
docker compose start
```

Start a specific service:

```bash
docker compose start web
```

Stop all services:

```bash
docker compose stop
```

Stop one service:

```bash
docker compose stop database
```

Restart all services:

```bash
docker compose restart
```

Restart one service:

```bash
docker compose restart web
```

The `start` and `stop` commands operate on existing containers.

They do not create or remove the containers.

#### Stopping and Removing Applications

The `docker compose down` command stops and removes containers and project networks.

Example:

```bash
docker compose down
```

Remove containers, networks, and associated anonymous volumes:

```bash
docker compose down -v
```

Remove project containers and images:

```bash
docker compose down --rmi all
```

**Important:** The `-v` option removes project-declared named volumes and attached anonymous volumes. This can permanently delete database data.

Use it carefully, especially in production environments.

#### Executing Commands Inside Services

The `docker compose exec` command executes a command inside an existing running service container.

Example:

```bash
docker compose exec web sh
```

Inspect application processes:

```bash
docker compose exec app ps aux
```

Open a database shell:

```bash
docker compose exec database psql -U appuser -d appdb
```

Run a command without allocating a terminal:

```bash
docker compose exec -T database \
    pg_isready -U appuser
```

The `-T` option disables pseudo-terminal allocation.

This is useful in scripts and automated environments.

#### Viewing Service Logs

Use `docker compose logs` to inspect service output.

Display logs from all services:

```bash
docker compose logs
```

Follow logs continuously:

```bash
docker compose logs -f
```

Display logs from one service:

```bash
docker compose logs web
```

Display the latest 100 lines:

```bash
docker compose logs --tail=100
```

Display logs with timestamps:

```bash
docker compose logs -t
```

Combine options:

```bash
docker compose logs \
    --follow \
    --tail=50 \
    app
```

Logs are essential for investigating application startup problems, database connection failures, and unexpected container exits.

#### Rebuilding Services

When application source code or a Dockerfile changes, rebuild the corresponding image.

Build all configured services:

```bash
docker compose build
```

Build one service:

```bash
docker compose build app
```

Build without using the build cache:

```bash
docker compose build --no-cache
```

Rebuild and recreate containers:

```bash
docker compose up -d --build
```

A successful image build does not necessarily mean that the application is healthy.

Always inspect the service status and logs after rebuilding.

#### Understanding Compose Networks

Docker Compose automatically creates a default network for a project when no custom network configuration is specified.

Services connected to the same default network can communicate using their service names.

For example:

```yaml
services:
  web:
    image: nginx:alpine

  database:
    image: postgres:16
```

Both services are connected to the project's default network.

The web service can resolve the database service using:

```text
database
```

Compose handles service discovery through Docker's embedded DNS functionality on user-defined networks.

#### Creating Custom Networks

You can define custom networks in the Compose file.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network

  backend:
    image: alpine
    command: ["sh", "-c", "sleep infinity"]
    networks:
      - frontend-network
      - backend-network

  database:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    networks:
      - backend-network

networks:
  frontend-network:
  backend-network:
```

This configuration creates two networks.

The frontend service connects only to the frontend network.

The backend service connects to both networks.

The database service connects only to the backend network.

This provides basic network segmentation between application components.

#### Understanding Network Isolation

Network segmentation can restrict which services can communicate directly.

For example:

```text
+--------------------------------+
|        Frontend Network        |
|                                |
|       +-------------+          |
|       |    Web      |          |
|       +-------------+          |
|              |                 |
+--------------|-----------------+
               |
               |
+--------------|-----------------+
|        Backend Network         |
|              |                 |
|       +-------------+          |
|       | Application |          |
|       +-------------+          |
|              |                 |
|       +-------------+          |
|       |  Database   |          |
|       +-------------+          |
|                                |
+--------------------------------+
```

In this design:

- The web service can communicate with the application service.
- The application service can communicate with the database.
- The web service is not directly connected to the database network.

This reduces unnecessary network exposure.

However, network membership is not a replacement for authentication, firewall rules, or application-level authorization.

#### Configuring Network Drivers

Compose supports Docker network drivers.

For example, configure a bridge network:

```yaml
services:
  web:
    image: nginx
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

Common Docker network drivers include:

| Driver | Purpose |
|---|---|
| bridge | Connects containers on a local Docker host. |
| host | Uses the host network namespace. |
| none | Disables ordinary container networking. |
| overlay | Connects containers across Docker hosts in supported Swarm environments. |
| macvlan | Assigns containers MAC addresses on an external network. |

Driver availability and behavior depend on the Docker environment.

#### Configuring Network Subnets and Gateways

You can configure IP address management for custom networks.

Example:

```yaml
services:
  app:
    image: alpine
    command: ["sh", "-c", "sleep infinity"]
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/16
          gateway: 172.30.0.1
```

This defines a bridge network with a specified subnet and gateway.

Docker allocates container IP addresses from the configured subnet.

Make sure custom subnets do not overlap with existing host, VPN, or external network ranges.

#### Configuring External Networks

A Compose application can connect to a Docker network created outside the project.

Create the network:

```bash
docker network create shared-network
```

Reference it in the Compose file:

```yaml
services:
  app:
    image: alpine
    command: ["sh", "-c", "sleep infinity"]
    networks:
      - shared

networks:
  shared:
    external: true
    name: shared-network
```

Start the application:

```bash
docker compose up -d
```

Compose uses the existing network rather than creating a project-owned network.

External networks are useful when multiple Compose projects need to communicate through a shared network.

#### Inspecting Compose Networks

List Docker networks:

```bash
docker network ls
```

Inspect a project network:

```bash
docker network inspect project_frontend-network
```

List Compose resources:

```bash
docker compose ps
```

Inspect a container's network configuration:

```bash
docker inspect \
    --format '{{json .NetworkSettings.Networks}}' \
    container-name
```

Test service name resolution from another container:

```bash
docker compose exec app getent hosts database
```

The `getent` utility must be available in the container image.

#### Understanding Network Aliases

Compose supports network aliases.

Aliases provide additional names through which a service can be discovered on a network.

Example:

```yaml
services:
  database:
    image: postgres:16
    networks:
      backend:
        aliases:
          - db
          - postgres-server

networks:
  backend:
```

Other services connected to the same network can resolve the database using its service name or configured aliases.

Aliases are useful when applications expect specific hostnames or when multiple services need stable discovery names.

#### Managing Network Configuration Safely

When configuring Compose networks:

1. Use separate networks for different application tiers.
2. Avoid publishing database ports unless external access is required.
3. Publish only the ports necessary for application access.
4. Prefer service names over hardcoded container IP addresses.
5. Avoid overlapping custom subnets.
6. Use external networks only when shared connectivity is necessary.
7. Restrict access to sensitive services.
8. Remember that published ports may be reachable outside the host.
9. Use authentication and encryption for application communication.
10. Inspect network configuration when troubleshooting connectivity.

#### Troubleshooting Docker Compose Applications

**Checking Service Status**

```bash
docker compose ps
```

**Inspecting Service Logs**

```bash
docker compose logs --tail=100
```

**Checking a Specific Service**

```bash
docker compose logs database
```

**Validating Configuration**

```bash
docker compose config
```

**Inspecting Running Processes**

```bash
docker compose top
```

**Inspecting Network Connectivity**

```bash
docker compose exec app getent hosts database
```

**Checking Database Readiness**

```bash
docker compose exec database \
    pg_isready -U appuser
```

**Rebuilding a Service**

```bash
docker compose up -d --build app
```

Common problems include:

| Problem | Possible Cause |
|---|---|
| Service fails to start | Invalid configuration or image startup failure. |
| Application cannot connect to database | Incorrect hostname, credentials, network, or database readiness. |
| Port already allocated | Another process is using the host port. |
| Container exits immediately | Main process terminates or application configuration is invalid. |
| Data disappears after recreation | Data was not stored in persistent storage. |
| Service is unhealthy | Health-check command fails or the application is not ready. |
| Image build fails | Invalid Dockerfile, missing files, or unavailable dependencies. |
| DNS resolution fails | Services are not connected to the same suitable network or DNS configuration is incorrect. |

#### Understanding Docker Compose Best Practices

1. Keep Compose files organized and readable.
2. Use explicit image versions.
3. Store persistent application data in named volumes.
4. Separate services according to their responsibilities.
5. Use custom networks for application segmentation.
6. Avoid unnecessary host port publishing.
7. Use environment files for configuration.
8. Never commit production credentials to source control.
9. Configure health checks for important services.
10. Use `depends_on` carefully and implement application-level connection retries.
11. Set suitable resource limits.
12. Avoid privileged containers unless absolutely necessary.
13. Use non-root application users.
14. Validate configuration with `docker compose config`.
15. Monitor service logs and resource consumption regularly.

#### Summary

Docker Compose simplifies the management of multi-container applications by defining services, networks, volumes, and configurations in YAML files.

Compose allows administrators to start, stop, rebuild, scale, and troubleshoot application services using a consistent command-line interface.

It also provides service discovery through Docker networks, persistent storage through volumes, and environment-specific configuration through environment files and multiple Compose files.

Understanding Docker Compose is essential for managing development environments, testing application stacks, and deploying containerized applications.

**Additional Resources:**

- Docker Compose Documentation: https://docs.docker.com/compose/
- Compose File Reference: https://docs.docker.com/reference/compose-file/
- Docker Compose CLI: https://docs.docker.com/reference/cli/docker/compose/
- Compose Networking: https://docs.docker.com/compose/how-tos/networking/
- Compose Volumes: https://docs.docker.com/engine/storage/volumes/
- Compose Environment Variables: https://docs.docker.com/compose/how-tos/environment-variables/
- Compose Profiles: https://docs.docker.com/compose/how-tos/profiles/
- Compose FAQ: https://docs.docker.com/compose/support-and-feedback/faq/

---


## Container Security and Best Practices

Container security is the practice of protecting containerized applications, images, runtimes, infrastructure, and their underlying host systems from security threats.

Although containers provide isolation between applications, they share the host operating system kernel. This means that a security weakness in the container runtime, kernel, configuration, or application can potentially affect other containers or the host system.

Securing containerized environments requires multiple layers of protection, including:

- Secure container images.
- Least-privilege execution.
- Linux namespaces and control groups.
- Linux capabilities.
- Seccomp and security profiles.
- Network isolation.
- Resource restrictions.
- Secret management.
- Image vulnerability scanning.
- Runtime monitoring.
- Regular updates and maintenance.

Container security should be considered throughout the entire container lifecycle, from building images to deploying, running, monitoring, and removing containers.

### Understanding Container Security Risks

#### Understanding the Container Security Model

Containers provide process isolation using Linux kernel features such as namespaces and control groups.

However, containers are not completely independent operating systems.

Unlike virtual machines, containers share the host kernel.

This creates a security model in which multiple components must work together to maintain isolation.

The main components of container security include:

| Component | Security Responsibility |
|---|---|
| Host Operating System | Protects the underlying kernel and system resources. |
| Container Runtime | Creates and manages isolated containers. |
| Namespaces | Isolate processes, networks, mounts, and other resources. |
| Control Groups | Control and account for resource consumption. |
| Linux Capabilities | Divide root privileges into smaller permissions. |
| Seccomp | Restricts available system calls. |
| AppArmor and SELinux | Apply mandatory access control policies. |
| Container Images | Provide the application filesystem and dependencies. |
| Network Configuration | Controls communication between containers and external systems. |

A weakness in any of these components can introduce security risks.

#### Understanding Container Escape

Container escape occurs when a process inside a container gains access to resources outside its intended isolation boundary.

In severe cases, an attacker may gain access to the host operating system.

Possible causes include:

- Vulnerabilities in the Linux kernel.
- Container runtime vulnerabilities.
- Insecure privileged containers.
- Excessive Linux capabilities.
- Dangerous host filesystem mounts.
- Misconfigured namespaces.
- Exposed runtime sockets.
- Incorrect security policies.

For example, mounting the Docker socket inside a container can provide access to Docker Engine operations.

Consider this configuration:

```bash
docker run -d \
    -v /var/run/docker.sock:/var/run/docker.sock \
    nginx
```

The container now has access to the Docker daemon's Unix socket.

If an attacker gains control of a process that can communicate with this socket, they may be able to create containers with extensive host access.

**Important:** Access to the Docker daemon socket is highly privileged. It should not be exposed to untrusted containers.

#### Understanding Privileged Container Risks

Docker supports privileged containers through the `--privileged` option.

Example:

```bash
docker run --privileged ubuntu
```

A privileged container receives significantly expanded access to host resources and Linux capabilities.

Depending on the environment and configuration, it may gain access to devices, kernel interfaces, and operations normally restricted in ordinary containers.

Privileged containers weaken the isolation boundary between the container and the host.

Potential risks include:

- Access to sensitive host devices.
- Increased kernel attack surface.
- Ability to perform dangerous system operations.
- Potential modification of host resources.
- Greater impact if the container is compromised.

Avoid privileged containers unless a specific, justified requirement exists.

Prefer granting only the capabilities and device access required by the application.

#### Understanding Excessive Container Permissions

Containers may run processes as the root user by default.

For example:

```bash
docker run ubuntu id
```

The output may show:

```text
uid=0(root) gid=0(root) groups=0(root)
```

Running as root inside a container does not automatically mean that the process has unrestricted root access to the host.

However, container root can still access resources available inside the container and may become dangerous when combined with:

- Excessive capabilities.
- Writable host mounts.
- Privileged mode.
- Runtime socket access.
- Kernel vulnerabilities.
- Weak security profiles.

A compromised root process can have a much greater impact than a process running with restricted permissions.

Use a non-root user whenever possible.

#### Understanding Insecure Container Images

Container images may contain outdated packages, vulnerable libraries, unnecessary utilities, or malicious components.

Common image-related security problems include:

1. Using outdated base images.
2. Installing unnecessary packages.
3. Using untrusted image registries.
4. Running applications as root.
5. Including credentials in image layers.
6. Using mutable image tags without verification.
7. Failing to scan images for vulnerabilities.
8. Including development tools in production images.

For example:

```dockerfile
FROM ubuntu:latest

RUN apt update && apt install -y \
    curl \
    wget \
    net-tools \
    vim \
    git

COPY . /app

CMD ["./app"]
```

This image may contain more software than the application actually needs.

Every additional package can increase the image's attack surface.

Prefer minimal, maintained base images and install only necessary dependencies.

#### Understanding Sensitive Data Exposure

Containerized applications frequently require credentials and other sensitive information.

Examples include:

- Database passwords.
- API keys.
- Access tokens.
- SSH private keys.
- TLS private keys.
- Cloud provider credentials.
- Encryption keys.

Placing these values directly inside a Dockerfile is dangerous.

For example:

```dockerfile
FROM alpine

ENV DATABASE_PASSWORD=mysecretpassword
```

This is insecure because the value may remain visible through image configuration, image history, or other inspection mechanisms.

Similarly, copying a secret into an image and deleting it in a later build step does not reliably remove it from previous image layers.

Use appropriate secret-management mechanisms instead.

#### Understanding Container Network Security Risks

Containers frequently communicate with other containers, host services, and external systems.

Poor network configuration can expose internal services to unauthorized access.

Common risks include:

- Publishing unnecessary container ports.
- Exposing database services publicly.
- Allowing unrestricted container-to-container communication.
- Using insecure application protocols.
- Exposing administrative interfaces.
- Connecting sensitive services to unnecessary networks.
- Running containers with access to host networking.

For example:

```bash
docker run -d \
    -p 5432:5432 \
    postgres
```

This publishes PostgreSQL's port on the host's network interfaces by default.

If external access is not required, avoid publishing the database port.

A safer local-only example is:

```bash
docker run -d \
    -p 127.0.0.1:5432:5432 \
    postgres
```

For internal application communication, use a dedicated Docker network without publishing the database port.

#### Understanding Resource Exhaustion Attacks

A compromised or malfunctioning container can consume excessive host resources.

This can affect other containers and potentially make the host system unavailable.

Common resource exhaustion scenarios include:

- Excessive CPU consumption.
- Memory exhaustion.
- Creating too many processes.
- Opening excessive file descriptors.
- Generating excessive network traffic.
- Consuming large amounts of disk space.
- Producing uncontrolled application logs.

For example, a container without suitable resource restrictions may consume a large portion of the host's available memory.

Use resource limits and monitor container activity.

#### Understanding Supply Chain Security

Container images are often built using third-party base images and external dependencies.

This introduces supply chain risks.

For example, an application image may depend on:

- A base operating system image.
- Language runtimes.
- Third-party libraries.
- Package repositories.
- External build tools.
- Container registry infrastructure.

A compromised dependency or malicious upstream image can introduce vulnerabilities into the final application.

Important supply chain security practices include:

1. Use trusted image publishers.
2. Verify image digests.
3. Scan dependencies and images.
4. Generate and review Software Bills of Materials (SBOMs).
5. Use image signatures and verification mechanisms.
6. Pin dependency versions.
7. Protect build pipelines and registry credentials.
8. Rebuild images when security updates become available.

### Managing Container Privileges

#### Understanding the Principle of Least Privilege

The principle of least privilege means that every process, container, and service should receive only the permissions necessary to perform its intended tasks.

This principle reduces the potential impact of compromised applications.

For example, a simple web server usually does not need:

- Access to all host devices.
- Unrestricted Linux capabilities.
- Host filesystem access.
- Docker daemon access.
- Privileged execution.
- Root user privileges.

A restricted container should have only the permissions required to run its application.

#### Running Containers as Non-Root Users

One of the simplest security improvements is running application processes as a non-root user.

Docker provides the `--user` option.

Example:

```bash
docker run --rm \
    --user 1000:1000 \
    alpine \
    id
```

The output should identify the process as UID 1000 and GID 1000.

You can also configure a non-root user inside a Dockerfile.

Example:

```dockerfile
FROM alpine

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

WORKDIR /app

COPY --chown=appuser:appgroup . /app

USER appuser

CMD ["./application"]
```

The `USER` instruction specifies the user that executes subsequent commands and the container's default runtime process.

Inspect the configured user:

```bash
docker image inspect \
    --format '{{.Config.User}}' \
    myapp:1.0
```

A non-root user should have appropriate permissions for application files, directories, and required resources.

**Important:** Running as a non-root user does not eliminate all security risks, but it reduces the permissions available to a compromised application.

#### Understanding Linux Capabilities

Linux capabilities divide traditional root privileges into smaller independent permissions.

Instead of granting a process unrestricted root privileges, administrators can grant only the capabilities required by the application.

Some common capabilities include:

| Capability | Description |
|---|---|
| `CAP_CHOWN` | Allows changing file ownership. |
| `CAP_DAC_OVERRIDE` | Bypasses certain file permission checks. |
| `CAP_NET_ADMIN` | Allows network administration operations. |
| `CAP_NET_RAW` | Allows using raw and packet sockets. |
| `CAP_NET_BIND_SERVICE` | Allows binding to privileged network ports. |
| `CAP_SYS_ADMIN` | Grants a broad collection of system administration privileges. |
| `CAP_SYS_PTRACE` | Allows process tracing operations. |
| `CAP_SETUID` | Allows changing process user IDs. |
| `CAP_SETGID` | Allows changing process group IDs. |
| `CAP_MKNOD` | Allows creating special files using `mknod`. |

Docker provides options for controlling capabilities.

Display the default capabilities:

```bash
docker run --rm alpine sh -c \
    'grep Cap /proc/self/status'
```

Inspect a container's capability configuration:

```bash
docker inspect container-name
```

#### Dropping Unnecessary Capabilities

The `--cap-drop` option removes capabilities from a container.

Example:

```bash
docker run -d \
    --cap-drop=ALL \
    nginx:alpine
```

This removes all capabilities from the container.

However, some applications require specific capabilities to function correctly.

You can add only the necessary capabilities using `--cap-add`.

Example:

```bash
docker run -d \
    --cap-drop=ALL \
    --cap-add=NET_BIND_SERVICE \
    nginx:alpine
```

This grants the container the capability to bind to privileged network ports while dropping the other capabilities.

**Important:** Do not blindly remove or add capabilities without understanding application requirements. Test the resulting configuration before deploying it.

#### Managing Container Privileges with Docker

Docker provides several options for reducing container privileges.

| Option | Purpose |
|---|---|
| `--user` | Runs the process using a specified UID and GID. |
| `--cap-drop` | Removes Linux capabilities. |
| `--cap-add` | Adds selected Linux capabilities. |
| `--security-opt` | Configures security-related runtime options. |
| `--read-only` | Makes the container root filesystem read-only. |
| `--no-new-privileges` | Prevents processes from gaining additional privileges through mechanisms such as setuid and setgid execution. |
| `--device` | Exposes a specific host device to the container. |
| `--privileged` | Grants extensive additional privileges and should generally be avoided. |

Example of a restricted container:

```bash
docker run -d \
    --name secure-nginx \
    --user 101:101 \
    --cap-drop=ALL \
    --security-opt=no-new-privileges:true \
    --read-only \
    nginx:alpine
```

This configuration introduces several security restrictions.

However, Nginx may require writable directories, additional capabilities, or configuration changes depending on its image and execution mode.

A read-only root filesystem can also require writable temporary filesystems or explicitly mounted writable directories.

Always test the configuration against the actual application.

#### Preventing Privilege Escalation

Privilege escalation occurs when a process gains permissions beyond those originally assigned to it.

Docker provides the `no-new-privileges` security option.

Example:

```bash
docker run --rm \
    --security-opt=no-new-privileges:true \
    alpine \
    id
```

This prevents processes from gaining additional privileges through mechanisms such as setuid and setgid execution.

It is a useful defense-in-depth measure.

However, it does not replace correct user permissions, capability restrictions, or security profiles.

#### Restricting Container Filesystem Access

A container can be configured with a read-only root filesystem.

Example:

```bash
docker run -d \
    --name readonly-container \
    --read-only \
    nginx:alpine
```

This prevents ordinary writes to the container's root filesystem.

Some applications require writable directories for temporary files, caches, or runtime state.

Docker supports temporary filesystems through `--tmpfs`.

Example:

```bash
docker run -d \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    nginx:alpine
```

This creates a temporary writable filesystem mounted at `/tmp`.

Data stored in a tmpfs filesystem is not persistent across container removal.

For persistent application data, use appropriately configured volumes.

#### Understanding User Namespace Remapping

User namespaces allow Linux to map user IDs inside a container to different user IDs on the host.

This can reduce the impact of container root privileges.

For example, a process running as UID 0 inside a container can be mapped to an unprivileged UID on the host.

Docker supports user namespace remapping through daemon configuration.

Example:

```json
{
  "userns-remap": "default"
}
```

This configuration belongs in the Docker daemon configuration file, commonly:

```text
/etc/docker/daemon.json
```

After configuring user namespace remapping, Docker must be restarted for the change to take effect.

User namespace remapping introduces additional considerations:

- File ownership on bind mounts.
- Volume permissions.
- Compatibility with certain applications.
- Access to host resources.
- Runtime configuration.

Do not assume all existing container workloads will work without changes.

### Securing Docker Images and Containers

#### Using Trusted Base Images

The base image is the starting point for building a container image.

An insecure or outdated base image can introduce vulnerabilities into every image built from it.

Prefer maintained images from trusted publishers and official repositories.

For example:

```dockerfile
FROM alpine:3.22
```

Or:

```dockerfile
FROM python:3.13-slim
```

The exact versions should be selected according to application compatibility and current security maintenance.

Avoid relying on mutable tags such as:

```dockerfile
FROM ubuntu:latest
```

A mutable tag can point to different image contents over time.

For stronger reproducibility, use an image digest:

```dockerfile
FROM alpine:3.22@sha256:<verified-digest>
```

Replace the placeholder with a real, verified digest.

A digest identifies a specific image manifest or image index and helps ensure that the expected image content is used.

#### Minimizing Container Images

Smaller images generally contain fewer packages and components that could introduce vulnerabilities.

For example, instead of installing unnecessary utilities in a production image:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y \
        curl \
        wget \
        vim \
        git \
        net-tools
```

Use a smaller image with only the required runtime dependencies.

Example:

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

CMD ["python", "app.py"]
```

This example is smaller than a typical full development environment, although the exact image size depends on dependencies and build configuration.

Further image optimization can include:

- Removing unnecessary build dependencies.
- Using multi-stage builds.
- Avoiding unnecessary package installations.
- Cleaning package manager caches.
- Excluding development files.
- Using `.dockerignore`.

#### Understanding Multi-Stage Builds

Multi-stage builds separate build dependencies from the final runtime image.

This helps reduce image size and avoids including unnecessary compilers and development tools in production.

Example:

```dockerfile
FROM golang:1.24 AS builder

WORKDIR /app

COPY . .

RUN go build -o application .

FROM alpine:3.22

WORKDIR /app

COPY --from=builder /app/application .

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

USER appuser

CMD ["./application"]
```

The first stage builds the application.

The second stage contains only the compiled application and its runtime environment.

This reduces the number of tools and dependencies available inside the final container.

The base image versions should be checked against the project's compatibility and security requirements.

#### Using .dockerignore

The `.dockerignore` file prevents unnecessary files from being included in the Docker build context.

Create:

```text
.dockerignore
```

Example:

```dockerignore
.git
.gitignore
.env
.env.*
*.log
*.tmp
node_modules
__pycache__
.pytest_cache
.venv
venv
```

This prevents matching files and directories from being sent as part of the build context.

It can help prevent accidental inclusion of:

- Credentials.
- Local development files.
- Git metadata.
- Temporary files.
- Dependency directories.
- Logs and caches.

Be careful when writing ignore patterns so that files required by the build are not excluded.

#### Avoiding Secrets in Docker Images

Never place sensitive credentials directly inside Dockerfiles.

Avoid:

```dockerfile
ENV API_KEY=secret123
```

Also avoid:

```dockerfile
COPY private-key.pem /app/
```

Even if a file is deleted in a later build instruction, it may remain recoverable from an earlier image layer.

Docker BuildKit supports build secrets.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine

RUN --mount=type=secret,id=api_key \
    API_KEY="$(cat /run/secrets/api_key)" && \
    ./build-script
```

Build the image:

```bash
docker build \
    --secret id=api_key,src=./api_key.txt \
    -t secure-app .
```

Build secrets are intended for temporary access during image builds and are not automatically stored in the resulting image layers.

For runtime secrets, use an appropriate secret-management system or supported runtime secret mechanism.

#### Managing Docker Secrets

Docker supports secrets for providing sensitive information to services.

For example, with Docker Compose:

```yaml
services:
  app:
    image: myapp:1.0
    secrets:
      - database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

The application can access the secret through the mounted file, commonly under:

```text
/run/secrets/database_password
```

This is preferable to embedding credentials directly in the image.

However, Compose secrets backed by local files are not automatically equivalent to an encrypted enterprise secret-management system.

Protect the source files with appropriate host permissions and access controls.

For production systems, consider dedicated secret managers or orchestrator-managed secrets.

#### Scanning Container Images for Vulnerabilities

Image scanning identifies known security vulnerabilities in operating system packages and application dependencies.

Common vulnerability scanners include:

- Trivy.
- Docker Scout.
- Grype.
- Clair.

For example, Trivy can scan a local Docker image.

Install Trivy using the appropriate official installation instructions for your Linux distribution.

Scan an image:

```bash
trivy image nginx:alpine
```

Scan an application image:

```bash
trivy image myapp:1.0
```

Display only selected vulnerability severities:

```bash
trivy image \
    --severity HIGH,CRITICAL \
    myapp:1.0
```

Generate a JSON report:

```bash
trivy image \
    --format json \
    --output image-report.json \
    myapp:1.0
```

Image scanning can help identify:

- Vulnerable operating system packages.
- Vulnerable application libraries.
- Known CVEs.
- Outdated dependencies.
- Certain configuration and secret-related issues, depending on the scanner and scan mode.

**Important:** A vulnerability scanner does not prove that an image is completely secure. Findings must be reviewed in context, and scans should be repeated as vulnerability databases and dependencies change.

#### Verifying Image Integrity

Image integrity verification helps ensure that images come from trusted sources and have not been unexpectedly modified.

Useful mechanisms include:

- Image digests.
- Digital signatures.
- Trusted registries.
- Signed build artifacts.
- Software supply chain attestations.

Inspect an image digest:

```bash
docker image inspect \
    --format '{{index .RepoDigests 0}}' \
    nginx:alpine
```

The output may contain a repository reference and SHA-256 digest when the image has an available repository digest.

A digest provides content identification, but it does not independently prove that the publisher is trustworthy.

Use signature verification and trusted publisher policies where available.

#### Using Read-Only Container Filesystems

Making the root filesystem read-only can prevent an attacker from modifying application files or installing additional tools inside a running container.

Example:

```bash
docker run -d \
    --name secure-app \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    nginx:alpine
```

The container's root filesystem is read-only, while `/tmp` is writable through a temporary filesystem.

Some applications need additional writable directories.

Identify those requirements before enabling read-only mode.

#### Applying Seccomp Security Profiles

Seccomp is a Linux kernel feature that restricts the system calls a process can use.

Docker applies a default seccomp profile in supported configurations.

This profile restricts a number of potentially dangerous system calls.

You can specify a custom seccomp profile:

```bash
docker run -d \
    --security-opt seccomp=/path/to/seccomp.json \
    nginx:alpine
```

A custom seccomp profile should be carefully tested because blocking required system calls may prevent the application from starting or functioning correctly.

Avoid using:

```bash
--security-opt seccomp=unconfined
```

unless a specific, justified requirement exists.

Disabling seccomp restrictions increases the available kernel attack surface.

#### Applying AppArmor and SELinux

AppArmor and SELinux provide mandatory access control.

They restrict how processes can interact with files, capabilities, devices, and other system resources.

Docker may apply the default AppArmor profile on systems where AppArmor is available and supported.

Inspect AppArmor profiles:

```bash
sudo aa-status
```

Inspect SELinux status:

```bash
getenforce
```

Check the SELinux context of a process or file:

```bash
ls -Z
```

On SELinux-enabled systems, Docker supports security labels for containers and mounts.

Example:

```bash
docker run -d \
    --security-opt label=type:container_t \
    nginx:alpine
```

Exact SELinux options and policies depend on the host distribution and Docker configuration.

For bind mounts, SELinux labeling options such as `:z` and `:Z` may be required in some environments.

Example:

```bash
docker run -d \
    -v ./data:/app/data:Z \
    myapp:1.0
```

The `:Z` option requests a private SELinux label for the mount.

Do not disable SELinux or AppArmor simply to resolve a permission problem. Investigate the policy and correct the required access.

#### Securing Container Networks

Network security is an important part of container protection.

Use dedicated networks to separate application components.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend

  backend:
    image: myapp:1.0
    networks:
      - frontend
      - backend

  database:
    image: postgres:16
    networks:
      - backend

networks:
  frontend:
  backend:
```

In this configuration:

- The frontend can communicate with the backend.
- The backend can communicate with the database.
- The frontend is not directly connected to the database network.

Additional security practices include:

1. Publish only required ports.
2. Bind administrative interfaces to loopback when appropriate.
3. Use encrypted communication for sensitive traffic.
4. Restrict access to internal services.
5. Avoid unnecessary host networking.
6. Monitor network traffic.
7. Protect Docker daemon access.
8. Apply host firewall policies carefully.

#### Protecting Docker Daemon Access

The Docker daemon is a highly privileged component.

Access to its control socket can provide extensive control over containers and, depending on configuration, the host.

The default Unix socket is commonly:

```text
/var/run/docker.sock
```

Inspect its permissions:

```bash
ls -l /var/run/docker.sock
```

Avoid exposing the Docker daemon through an unauthenticated TCP endpoint.

If remote Docker management is required, use secure transport and proper authentication, such as SSH-based access or appropriately configured TLS.

Also remember that membership in the Docker group commonly grants privileges equivalent to root on the host.

Treat Docker group membership as a privileged administrative permission.

#### Monitoring Container Security

Security does not end when a container starts.

Running containers should be monitored for unexpected behavior.

Useful Docker commands include:

Inspect running containers:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect container-name
```

View container logs:

```bash
docker logs container-name
```

Inspect resource consumption:

```bash
docker stats
```

Inspect container processes:

```bash
docker top container-name
```

Check the configured user:

```bash
docker inspect \
    --format '{{.Config.User}}' \
    container-name
```

Check privileged mode:

```bash
docker inspect \
    --format '{{.HostConfig.Privileged}}' \
    container-name
```

These commands help administrators identify configuration problems and investigate suspicious container activity.

### Applying Containerization Best Practices

#### Following a Defense-in-Depth Strategy

Defense in depth means using multiple security controls instead of relying on a single protection mechanism.

For example, a secure application deployment may combine:

- A maintained and scanned base image.
- A non-root container user.
- Dropped unnecessary capabilities.
- Seccomp and AppArmor or SELinux.
- Read-only root filesystem.
- Restricted network access.
- Resource limits.
- Protected secrets.
- Runtime monitoring.
- Regular security updates.

If one security control fails, additional layers can still reduce the impact of an attack.

#### Keeping Images and Dependencies Updated

Outdated images and libraries may contain known vulnerabilities.

Regularly update:

- Base images.
- Operating system packages.
- Application dependencies.
- Container runtime software.
- Docker Engine.
- Security profiles.
- Host kernel packages.

For example, pull an updated image:

```bash
docker pull nginx:alpine
```

Rebuild an application image:

```bash
docker compose build --pull
```

Recreate services using updated images:

```bash
docker compose up -d
```

Updating images should be performed through a controlled process.

Test changes before deploying them to production, and maintain a rollback strategy.

#### Using Minimal and Reproducible Images

Production images should contain only the software required to run the application.

Recommended practices include:

1. Use maintained base images.
2. Pin dependency versions where appropriate.
3. Prefer multi-stage builds.
4. Remove unnecessary build tools.
5. Use `.dockerignore`.
6. Avoid mutable tags for critical deployments.
7. Use image digests when reproducibility is required.
8. Generate and retain build metadata.
9. Scan images before deployment.
10. Rebuild images regularly.

Minimal images reduce attack surface and simplify maintenance.

#### Applying Resource Restrictions

Resource restrictions prevent a container from consuming unlimited host resources.

For example:

```bash
docker run -d \
    --name limited-app \
    --cpus=1.5 \
    --memory=512m \
    --memory-swap=512m \
    --pids-limit=100 \
    nginx:alpine
```

This configures:

- A CPU limit of approximately 1.5 CPU cores.
- A memory limit of 512 MB.
- A memory-plus-swap limit of 512 MB.
- A maximum of 100 processes and threads counted by the PID controller.

The exact behavior of memory and swap limits depends on host kernel and Docker configuration.

Resource restrictions are important for both availability and security.

#### Managing Persistent Data Securely

Container data should be stored using appropriate storage mechanisms.

Use named volumes for persistent application data:

```yaml
services:
  database:
    image: postgres:16
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

Apply suitable host-level permissions and backup policies.

Important practices include:

- Restricting access to volume data.
- Avoiding unnecessary writable bind mounts.
- Using read-only mounts where possible.
- Protecting database backups.
- Encrypting sensitive data at rest where required.
- Testing restoration procedures.
- Avoiding accidental volume deletion.

Remember that deleting a container does not necessarily delete its named volumes.

However, commands such as `docker compose down -v` can remove project volumes.

#### Managing Secrets Securely

Use dedicated secret-management mechanisms rather than storing sensitive values in source code.

Examples include:

- Docker Compose secrets.
- Docker Swarm secrets.
- Cloud secret managers.
- External secret-management systems.
- Secure CI/CD secret stores.

Follow these practices:

1. Avoid committing secrets to Git.
2. Restrict access to secret files.
3. Rotate credentials regularly.
4. Avoid printing secrets in logs.
5. Use separate credentials for different environments.
6. Revoke compromised credentials immediately.
7. Avoid passing sensitive values through command-line arguments when safer mechanisms are available.

#### Securing Container Build Pipelines

Container security should begin during the image build process.

A secure CI/CD pipeline should include:

1. Source code validation.
2. Dependency vulnerability scanning.
3. Dockerfile security checks.
4. Image building.
5. Image vulnerability scanning.
6. Image signing or provenance verification.
7. Policy validation.
8. Controlled registry publishing.
9. Deployment approval.
10. Runtime monitoring.

Automating these checks reduces the chance of deploying insecure images.

Useful tools include:

- Trivy for vulnerability scanning.
- Hadolint for Dockerfile linting.
- Docker Scout for image analysis.
- Grype for vulnerability scanning.
- Syft for Software Bill of Materials generation.

Example:

```bash
hadolint Dockerfile
```

Generate an SBOM using Syft:

```bash
syft myapp:1.0 -o spdx-json
```

An SBOM documents the software components contained in an image.

It helps administrators understand which dependencies may be affected by newly discovered vulnerabilities.

#### Applying a Container Security Checklist

Before deploying a containerized application, review the following checklist:

**Image Security**

- [ ] Use trusted and maintained base images.
- [ ] Pin important image versions or digests.
- [ ] Remove unnecessary packages and dependencies.
- [ ] Scan images for known vulnerabilities.
- [ ] Avoid embedding credentials in images.
- [ ] Use `.dockerignore` to exclude sensitive files.
- [ ] Use multi-stage builds where appropriate.

**Runtime Security**

- [ ] Run containers as non-root users.
- [ ] Drop unnecessary Linux capabilities.
- [ ] Avoid privileged containers.
- [ ] Enable `no-new-privileges` where appropriate.
- [ ] Use read-only root filesystems where practical.
- [ ] Apply seccomp and mandatory access control profiles.
- [ ] Restrict access to host devices and filesystems.

**Network Security**

- [ ] Publish only required ports.
- [ ] Separate application services using networks.
- [ ] Avoid unnecessary host networking.
- [ ] Protect internal services.
- [ ] Use encrypted communication where required.
- [ ] Avoid exposing the Docker daemon.

**Resource and Data Security**

- [ ] Configure CPU and memory limits.
- [ ] Configure process limits.
- [ ] Protect persistent volumes.
- [ ] Back up important data.
- [ ] Manage secrets securely.
- [ ] Monitor logs and resource consumption.

**Maintenance and Monitoring**

- [ ] Keep Docker Engine and the host kernel updated.
- [ ] Rebuild images when security updates are available.
- [ ] Monitor running containers.
- [ ] Review image scan reports.
- [ ] Maintain incident response procedures.
- [ ] Test backups and recovery procedures.

#### Understanding Common Container Security Mistakes

| Mistake | Potential Risk | Recommended Practice |
|---|---|---|
| Running every container as root | Excessive privileges | Use non-root users. |
| Using `--privileged` unnecessarily | Weakened isolation | Grant only required permissions. |
| Mounting the Docker socket | Host-level administrative access | Avoid exposing the socket. |
| Using outdated images | Known vulnerabilities | Update and scan images. |
| Embedding credentials in Dockerfiles | Secret exposure | Use secure secret mechanisms. |
| Publishing every container port | Unnecessary network exposure | Publish only required ports. |
| Ignoring resource limits | Resource exhaustion | Apply CPU, memory, and PID limits. |
| Disabling security profiles | Increased attack surface | Keep appropriate restrictions enabled. |
| Using writable host mounts unnecessarily | Host filesystem modification | Prefer restricted or read-only mounts. |
| Ignoring logs and monitoring | Delayed incident detection | Monitor container behavior. |

#### Summary

Container security requires protecting every layer of the container environment, including the host operating system, runtime, images, application processes, storage, and networks.

Running containers with minimal privileges, using trusted images, restricting Linux capabilities, applying security profiles, protecting secrets, and monitoring runtime behavior significantly reduce security risks.

The most important principle is to treat every container as a potentially vulnerable application and limit the damage it can cause if compromised.

**Additional Resources:**

- Docker Security: https://docs.docker.com/engine/security/
- Docker Security Best Practices: https://docs.docker.com/build/building/best-practices/
- Docker Engine Security: https://docs.docker.com/engine/security/
- Linux Capabilities: https://man7.org/linux/man-pages/man7/capabilities.7.html
- Linux Namespaces: https://man7.org/linux/man-pages/man7/namespaces.7.html
- Linux Seccomp: https://man7.org/linux/man-pages/man2/seccomp.2.html
- OWASP Docker Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
- Trivy Documentation: https://trivy.dev/
- Hadolint: https://github.com/hadolint/hadolint
- Open Container Initiative: https://opencontainers.org/

---


## Practical Exercises

The following exercises are designed to reinforce the concepts covered throughout Day 15. They provide hands-on experience with containerization, Docker, container lifecycle management, storage, networking, Linux isolation technologies, resource management, Docker Compose, and container security.

**Important:** Perform these exercises in a local Linux environment, virtual machine, or dedicated lab system. Avoid running destructive commands on production systems. Some exercises require Docker Engine, Docker Compose, and additional tools to be installed.

### Exercise 1: Understanding Containerization

**Objective:** Understand the differences between containers and virtual machines and explore the basic containerization architecture.

**Tasks:**

1. Explain what containerization is and why it is used.
2. Compare containers and virtual machines.
3. Identify the responsibilities of the host operating system and container runtime.
4. Explain how containers share the host kernel.
5. Identify the main technologies used to isolate containers.
6. Explain the role of namespaces and cgroups.

**Commands:**

```bash
uname -a
hostname
ps aux
lsns
```

**Expected Results:**

- Understand the fundamental concepts of containerization.
- Identify the differences between containers and virtual machines.
- Understand the role of Linux kernel isolation technologies.

### Exercise 2: Installing and Configuring Docker

**Objective:** Install Docker Engine and verify that the Docker environment is configured correctly.

**Tasks:**

1. Install Docker Engine using the official instructions for your Linux distribution.
2. Install the Docker CLI.
3. Start and enable the Docker service.
4. Check the Docker service status.
5. Display Docker Engine information.
6. Verify that Docker can execute containers.
7. Inspect the Docker daemon configuration.

**Commands:**

```bash
sudo systemctl start docker

sudo systemctl enable docker

sudo systemctl status docker

docker --version

docker info

sudo docker run hello-world
```

Inspect the Docker daemon configuration if available:

```bash
sudo cat /etc/docker/daemon.json
```

**Expected Results:**

- Docker Engine is installed and running.
- The Docker service starts automatically when configured to do so.
- The Docker CLI communicates successfully with the Docker daemon.
- A test container runs successfully.

**Note:** Docker installation procedures differ between distributions. Follow the official Docker documentation and avoid applying repository configurations intended for another distribution.

### Exercise 3: Working with Docker Images

**Objective:** Learn how to find, download, inspect, build, and manage Docker images.

**Tasks:**

1. Search for an Nginx image.
2. Download the Alpine-based Nginx image.
3. List all locally available images.
4. Inspect image metadata.
5. Display the image history.
6. Identify the image ID, tags, and repository digest when available.
7. Remove an unused image.

**Commands:**

```bash
docker search nginx

docker pull nginx:alpine

docker images

docker image ls

docker image inspect nginx:alpine

docker history nginx:alpine

docker image inspect \
    --format '{{.Id}}' nginx:alpine
```

Remove the image after removing any containers that depend on it:

```bash
docker rmi nginx:alpine
```

**Expected Results:**

- Understand how Docker images are retrieved and stored.
- Identify image metadata and layers.
- Understand the relationship between images and containers.
- Practice basic image management.

### Exercise 4: Building a Custom Docker Image

**Objective:** Create a custom Docker image using a Dockerfile.

**Tasks:**

1. Create a directory named `docker-image-lab`.
2. Create an `index.html` file.
3. Write a Dockerfile using `nginx:alpine` as the base image.
4. Copy the HTML file into the appropriate Nginx document directory.
5. Build the custom image.
6. Inspect the resulting image.
7. Run a container using the custom image.
8. Verify that the application serves your HTML page.

**Commands:**

```bash
mkdir docker-image-lab

cd docker-image-lab

echo "<h1>Welcome to RootBound</h1>" > index.html
```

Create a Dockerfile:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build the image:

```bash
docker build -t rootbound-web:1.0 .
```

Inspect the image:

```bash
docker image inspect rootbound-web:1.0
```

Run the container:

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

**Expected Results:**

- Successfully build a custom Docker image.
- Understand the basic Dockerfile instructions.
- Run an application from a custom image.
- Access the application through a published host port.

### Exercise 5: Managing Docker Containers

**Objective:** Practice the Docker container lifecycle and common container management operations.

**Tasks:**

1. Create and run an Nginx container.
2. List running containers.
3. List all containers, including stopped ones.
4. Inspect the container configuration.
5. Display the container logs.
6. Execute a command inside the running container.
7. Stop and restart the container.
8. Pause and unpause the container.
9. Remove the container.

**Commands:**

```bash
docker run -d \
    --name nginx-lab \
    -p 8081:80 \
    nginx:alpine

docker ps

docker ps -a

docker inspect nginx-lab

docker logs nginx-lab

docker exec -it nginx-lab sh

docker stop nginx-lab

docker start nginx-lab

docker restart nginx-lab

docker pause nginx-lab

docker unpause nginx-lab

docker stop nginx-lab

docker rm nginx-lab
```

**Expected Results:**

- Understand the container lifecycle.
- Practice starting, stopping, restarting, and removing containers.
- Inspect container configuration and logs.
- Execute commands inside running containers.

### Exercise 6: Understanding Container Storage

**Objective:** Explore container storage and understand the difference between the writable container layer, bind mounts, and named volumes.

**Tasks:**

1. Run a container and create a file inside it.
2. Remove the container and observe what happens to its writable layer.
3. Create a named Docker volume.
4. Mount the volume into a container.
5. Store data inside the volume.
6. Remove the container and create another container using the same volume.
7. Verify that the stored data remains available.
8. Create a bind mount and access a host directory from a container.
9. Inspect the storage configuration.

**Commands:**

Create a volume:

```bash
docker volume create rootbound-data
```

Run a container with the volume:

```bash
docker run -d \
    --name storage-lab \
    -v rootbound-data:/data \
    alpine \
    sleep infinity
```

Create a file inside the volume:

```bash
docker exec storage-lab sh -c \
    'echo "Persistent Docker Data" > /data/example.txt'
```

Inspect the volume:

```bash
docker volume inspect rootbound-data
```

Remove the container:

```bash
docker rm -f storage-lab
```

Create another container using the same volume:

```bash
docker run --rm \
    -v rootbound-data:/data \
    alpine \
    cat /data/example.txt
```

Create a bind mount:

```bash
mkdir -p ~/rootbound-bind

echo "Host Directory Data" > ~/rootbound-bind/example.txt
```

Run a container:

```bash
docker run --rm \
    --mount type=bind,source="$HOME/rootbound-bind",target=/data,readonly \
    alpine \
    cat /data/example.txt
```

**Expected Results:**

- Understand container writable layers.
- Create and manage named volumes.
- Understand data persistence.
- Use bind mounts to share host directories.
- Inspect Docker storage configuration.

**Important:** Do not remove volumes containing important data. Commands such as `docker volume rm` and `docker volume prune` can permanently remove stored data.

### Exercise 7: Managing Docker Networks

**Objective:** Understand container networking and configure communication between multiple containers.

**Tasks:**

1. List available Docker networks.
2. Inspect the default bridge network.
3. Create a custom bridge network.
4. Run two containers connected to the same network.
5. Inspect their network configuration.
6. Test communication between the containers.
7. Publish a container port to the host.
8. Disconnect and reconnect a container to a network.
9. Remove the custom network after removing its connected containers.

**Commands:**

List networks:

```bash
docker network ls
```

Create a network:

```bash
docker network create rootbound-network
```

Run an Nginx container:

```bash
docker run -d \
    --name web-server \
    --network rootbound-network \
    nginx:alpine
```

Run a client container:

```bash
docker run --rm \
    --network rootbound-network \
    alpine \
    sh -c "apk add --no-cache curl && curl http://web-server"
```

Inspect the network:

```bash
docker network inspect rootbound-network
```

Run a container with a published port:

```bash
docker run -d \
    --name published-web \
    --network rootbound-network \
    -p 127.0.0.1:8082:80 \
    nginx:alpine
```

Test host access:

```bash
curl http://127.0.0.1:8082
```

Disconnect a container:

```bash
docker network disconnect rootbound-network web-server
```

Reconnect it:

```bash
docker network connect rootbound-network web-server
```

Clean up:

```bash
docker rm -f web-server published-web

docker network rm rootbound-network
```

**Expected Results:**

- Understand Docker bridge networking.
- Create and inspect custom networks.
- Communicate between containers using container names.
- Publish container ports securely.
- Manage container network connections.

### Exercise 8: Understanding Container Runtimes

**Objective:** Explore the container runtime architecture and understand the roles of containerd and runc.

**Tasks:**

1. Identify the Docker Engine components.
2. Check whether containerd is installed.
3. Inspect the containerd service.
4. Check the runc version.
5. Understand the relationship between Docker Engine, containerd, and runc.
6. Explore the OCI runtime and image specifications.
7. Identify the difference between a container and a running container task.

**Commands:**

Check containerd:

```bash
containerd --version

sudo systemctl status containerd
```

Check runc:

```bash
runc --version
```

Inspect Docker information:

```bash
docker info
```

If the `ctr` command is available, list containerd namespaces:

```bash
sudo ctr namespaces list
```

Inspect containers in a containerd namespace:

```bash
sudo ctr -n moby containers list
```

**Expected Results:**

- Understand the container runtime architecture.
- Identify the responsibilities of containerd and runc.
- Understand the relationship between OCI standards and container runtimes.
- Recognize that Docker containers and containerd tasks are different concepts.

**Note:** Docker installations and runtime configurations vary. Some commands require elevated privileges, and the `moby` namespace is commonly associated with Docker but is not universal. The `ctr` utility is a low-level containerd administration tool, not a replacement for the Docker CLI.

### Exercise 9: Exploring Linux Namespaces

**Objective:** Understand how Linux namespaces isolate container resources.

**Tasks:**

1. Display the namespaces used by the current shell.
2. Inspect the namespaces of a running container.
3. Compare the PID namespaces of the host and container.
4. Inspect the network namespace.
5. Explore mount namespace isolation.
6. Identify the relationship between a process and its namespace identifiers.

**Commands:**

Display namespaces:

```bash
lsns
```

Inspect the current shell namespaces:

```bash
ls -l /proc/self/ns/
```

Start a container:

```bash
docker run -d \
    --name namespace-lab \
    alpine \
    sleep infinity
```

Get the container's host PID:

```bash
docker inspect \
    --format '{{.State.Pid}}' \
    namespace-lab
```

Inspect its namespaces:

```bash
sudo ls -l /proc/$(docker inspect \
    --format '{{.State.Pid}}' namespace-lab)/ns/
```

Compare the process namespaces:

```bash
readlink /proc/self/ns/pid

sudo readlink /proc/$(docker inspect \
    --format '{{.State.Pid}}' namespace-lab)/ns/pid
```

Clean up:

```bash
docker rm -f namespace-lab
```

**Expected Results:**

- Understand Linux namespace isolation.
- Identify different namespace types.
- Compare host and container namespace identifiers.
- Understand how Docker uses Linux namespaces.

### Exercise 10: Understanding cgroups and Resource Control

**Objective:** Explore Linux control groups and understand how container resource consumption is managed.

**Tasks:**

1. Identify the cgroup version used by the host.
2. Inspect the cgroup configuration of a process.
3. Display the cgroup hierarchy.
4. Monitor cgroup resource usage.
5. Run a container with CPU and memory restrictions.
6. Inspect its resource configuration.
7. Monitor its resource consumption.

**Commands:**

Check cgroup information:

```bash
stat -fc %T /sys/fs/cgroup
```

Inspect process cgroups:

```bash
cat /proc/self/cgroup
```

Display the cgroup hierarchy:

```bash
systemd-cgls
```

Monitor cgroup activity:

```bash
systemd-cgtop
```

Run a resource-limited container:

```bash
docker run -d \
    --name resource-lab \
    --cpus=1 \
    --memory=256m \
    --pids-limit=100 \
    alpine \
    sleep infinity
```

Inspect its configuration:

```bash
docker inspect resource-lab
```

Monitor resource usage:

```bash
docker stats resource-lab
```

Clean up:

```bash
docker rm -f resource-lab
```

**Expected Results:**

- Understand the purpose of cgroups.
- Identify the cgroup version.
- Inspect process resource control information.
- Apply CPU, memory, and PID restrictions to containers.
- Monitor container resource consumption.

### Exercise 11: Managing Linux Capabilities

**Objective:** Understand Linux capabilities and restrict container privileges.

**Tasks:**

1. Inspect the default capabilities of a container.
2. Run a container with all capabilities dropped.
3. Add a specific capability.
4. Compare the capability configuration.
5. Explain why excessive capabilities increase security risks.
6. Identify situations where an application may require additional capabilities.

**Commands:**

Inspect capabilities:

```bash
docker run --rm alpine sh -c \
    'grep Cap /proc/self/status'
```

Drop all capabilities:

```bash
docker run --rm \
    --cap-drop=ALL \
    alpine \
    sh -c 'grep Cap /proc/self/status'
```

Add a specific capability:

```bash
docker run --rm \
    --cap-drop=ALL \
    --cap-add=NET_RAW \
    alpine \
    sh -c 'grep Cap /proc/self/status'
```

If the required utilities are installed, inspect capabilities with:

```bash
capsh --print
```

**Expected Results:**

- Understand the Linux capability model.
- Identify the difference between root privileges and individual capabilities.
- Practice dropping and adding capabilities.
- Understand the principle of least privilege.

**Note:** The availability and behavior of specific capabilities depend on the kernel, runtime, and container configuration.

### Exercise 12: Managing Seccomp and Security Profiles

**Objective:** Understand how seccomp and mandatory access control mechanisms restrict container operations.

**Tasks:**

1. Explain how seccomp filters system calls.
2. Inspect the security configuration of a container.
3. Run a container with Docker's default security configuration.
4. Compare its behavior with a custom seccomp profile.
5. Inspect AppArmor or SELinux status on the host.
6. Explain why disabling security profiles is dangerous.

**Commands:**

Inspect container security configuration:

```bash
docker inspect container-name
```

Run a container with the default security configuration:

```bash
docker run --rm alpine id
```

Inspect AppArmor:

```bash
sudo aa-status
```

Inspect SELinux:

```bash
getenforce
```

Check whether the kernel exposes seccomp support:

```bash
grep -E 'Seccomp|Seccomp_filters' /proc/self/status
```

**Expected Results:**

- Understand seccomp system call filtering.
- Identify the role of AppArmor and SELinux.
- Understand container security profiles.
- Recognize the importance of defense in depth.

**Note:** AppArmor and SELinux availability depends on the host distribution. Do not disable existing security policies to complete this exercise.

### Exercise 13: Managing Container Resource Limits and ulimits

**Objective:** Practice controlling CPU, memory, process counts, and file descriptor limits.

**Tasks:**

1. Display the current shell resource limits.
2. Inspect the maximum number of open files.
3. Inspect process-related limits.
4. Run a container with CPU and memory restrictions.
5. Configure a file descriptor limit for a container.
6. Apply a PID limit.
7. Monitor resource consumption.

**Commands:**

Display all shell limits:

```bash
ulimit -a
```

Inspect the open file limit:

```bash
ulimit -n
```

Inspect the process limit:

```bash
ulimit -u
```

Run a restricted container:

```bash
docker run -d \
    --name limits-lab \
    --cpus=1 \
    --memory=256m \
    --memory-swap=256m \
    --pids-limit=50 \
    --ulimit nofile=1024:2048 \
    alpine \
    sleep infinity
```

Inspect the container:

```bash
docker inspect limits-lab
```

Monitor resource usage:

```bash
docker stats limits-lab
```

Inspect processes:

```bash
docker top limits-lab
```

Clean up:

```bash
docker rm -f limits-lab
```

**Expected Results:**

- Understand soft and hard resource limits.
- Configure container CPU and memory restrictions.
- Apply process and file descriptor limits.
- Inspect resource consumption.
- Understand the difference between ulimits and cgroups.

### Exercise 14: Working with Docker Compose

**Objective:** Create and manage a multi-container application using Docker Compose.

**Tasks:**

1. Create a directory named `compose-lab`.
2. Create a Compose file.
3. Define an Nginx frontend service.
4. Define a Redis backend service.
5. Configure a custom network.
6. Start the application.
7. List running services.
8. Inspect service logs.
9. Execute a command inside a service.
10. Stop and remove the application.

**Commands:**

Create the project directory:

```bash
mkdir compose-lab

cd compose-lab
```

Create `compose.yaml`:

```yaml
services:
  frontend:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8083:80"
    networks:
      - frontend-network

  backend:
    image: redis:alpine
    networks:
      - frontend-network

networks:
  frontend-network:
    driver: bridge
```

Start the application:

```bash
docker compose up -d
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

View frontend logs:

```bash
docker compose logs frontend
```

Execute a command in the backend:

```bash
docker compose exec backend redis-cli PING
```

Inspect the services:

```bash
docker compose top
```

Stop the application:

```bash
docker compose down
```

**Expected Results:**

- Understand Docker Compose architecture.
- Define services and networks using YAML.
- Deploy multiple containers together.
- Manage service lifecycle and logs.
- Understand service-to-service communication.

### Exercise 15: Securing Docker Containers

**Objective:** Apply practical container security controls and reduce unnecessary privileges.

**Tasks:**

1. Run a container using a non-root user.
2. Drop unnecessary Linux capabilities.
3. Enable `no-new-privileges`.
4. Configure a read-only root filesystem.
5. Mount a temporary writable directory.
6. Inspect the container's security configuration.
7. Explain why privileged containers should be avoided.
8. Identify unnecessary host mounts and exposed ports.

**Commands:**

Run a restricted container:

```bash
docker run -d \
    --name secure-lab \
    --user 1000:1000 \
    --cap-drop=ALL \
    --security-opt=no-new-privileges:true \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    alpine \
    sleep infinity
```

Inspect its user:

```bash
docker inspect \
    --format '{{.Config.User}}' \
    secure-lab
```

Inspect privileged mode:

```bash
docker inspect \
    --format '{{.HostConfig.Privileged}}' \
    secure-lab
```

Inspect capability configuration:

```bash
docker inspect \
    --format '{{json .HostConfig.CapDrop}}' \
    secure-lab
```

Inspect security options:

```bash
docker inspect \
    --format '{{json .HostConfig.SecurityOpt}}' \
    secure-lab
```

Inspect the container filesystem:

```bash
docker exec secure-lab sh -c \
    'touch /root/test-file'
```

The write attempt should fail because the root filesystem is read-only.

Clean up:

```bash
docker rm -f secure-lab
```

**Expected Results:**

- Run containers with restricted privileges.
- Understand the security benefits of non-root execution.
- Apply capability restrictions.
- Use read-only filesystems.
- Inspect container security settings.

**Note:** This exercise uses a basic Alpine container to demonstrate security controls. Real applications may require specific writable paths, users, or capabilities. Adapt restrictions to the application's actual requirements.

### Exercise 16: Scanning and Auditing Container Images

**Objective:** Identify security vulnerabilities and improve image security.

**Tasks:**

1. Install Trivy using its official installation instructions.
2. Pull a maintained application image.
3. Scan the image for vulnerabilities.
4. Display only HIGH and CRITICAL findings.
5. Generate a JSON vulnerability report.
6. Generate an SBOM using Syft if available.
7. Review the scan results.
8. Identify outdated or vulnerable dependencies.
9. Suggest improvements to the Dockerfile.

**Commands:**

Pull an image:

```bash
docker pull nginx:alpine
```

Scan the image:

```bash
trivy image nginx:alpine
```

Filter vulnerability severity:

```bash
trivy image \
    --severity HIGH,CRITICAL \
    nginx:alpine
```

Generate a report:

```bash
trivy image \
    --format json \
    --output trivy-report.json \
    nginx:alpine
```

Generate an SBOM:

```bash
syft nginx:alpine -o spdx-json > sbom.json
```

**Expected Results:**

- Understand image vulnerability scanning.
- Identify known security issues in image dependencies.
- Generate security reports.
- Understand the purpose of an SBOM.
- Apply image security improvements.

**Note:** Scanner findings depend on the vulnerability database and the image version. A clean scan does not guarantee that an image is completely secure.

### Exercise 17: Building a Secure Multi-Container Application

**Objective:** Design and deploy a multi-container application using Docker Compose while applying container security principles.

**Project Requirements:**

Create an application with the following components:

1. **Frontend:** An Nginx container serving a simple web page.
2. **Backend:** An application container that handles requests.
3. **Database:** A PostgreSQL container for persistent storage.

**Tasks:**

1. Create a project directory.
2. Create a Dockerfile for the backend.
3. Create a frontend HTML page.
4. Create a `compose.yaml` file.
5. Configure separate frontend and backend networks.
6. Connect the frontend and backend services appropriately.
7. Connect the backend to PostgreSQL.
8. Store database data in a named volume.
9. Configure database credentials using a secret mechanism rather than hardcoding them into the image.
10. Run the application using Docker Compose.
11. Verify communication between services.
12. Ensure the database port is not unnecessarily published to the host.
13. Configure resource limits where supported.
14. Run application containers as non-root users where practical.
15. Inspect container logs and resource usage.
16. Scan custom images for vulnerabilities.
17. Test data persistence after restarting containers.
18. Document the security decisions made during deployment.

**Suggested Project Structure:**

```text
secure-app/
│
├── frontend/
│   └── index.html
│
├── backend/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
│
├── secrets/
│   └── db_password.txt
│
├── compose.yaml
└── .dockerignore
```

**Security Requirements:**

- Use trusted base images.
- Avoid running application processes as root.
- Do not expose database ports publicly.
- Use dedicated Docker networks.
- Use persistent storage for database data.
- Avoid embedding credentials in Dockerfiles.
- Restrict container capabilities.
- Apply resource limits.
- Scan application images.
- Monitor container logs and resource consumption.

**Expected Results:**

- Deploy a complete multi-container application.
- Understand communication between application components.
- Apply Docker networking and storage concepts.
- Implement practical container security controls.
- Understand the process of deploying a secure containerized application.

### Exercise 18: Final Containerization Challenge

**Objective:** Demonstrate the ability to design, build, deploy, manage, troubleshoot, and secure a complete containerized environment.

**Challenge:**

Build a small containerized environment from scratch using Docker and Docker Compose.

Your environment must include:

**1. Image Management**

- Select trusted base images.
- Create at least one custom Dockerfile.
- Build and tag custom images.
- Inspect image layers and metadata.
- Scan images for vulnerabilities.

**2. Container Management**

- Create and run multiple containers.
- Inspect container configurations.
- Execute commands inside containers.
- Monitor logs.
- Manage container lifecycle operations.

**3. Storage Management**

- Create named volumes.
- Configure bind mounts where necessary.
- Verify persistent data.
- Test data availability after container recreation.

**4. Network Management**

- Create custom bridge networks.
- Connect application services.
- Publish only necessary ports.
- Verify service discovery and communication.
- Inspect network configuration.

**5. Runtime and Isolation**

- Understand the roles of Docker Engine, containerd, and runc.
- Inspect Linux namespaces.
- Explore cgroup configuration.
- Understand OCI runtime concepts.

**6. Resource Management**

- Apply CPU and memory limits.
- Configure process limits.
- Set file descriptor limits.
- Monitor resource usage.

**7. Security**

- Run applications as non-root users.
- Drop unnecessary capabilities.
- Apply security profiles where supported.
- Use read-only filesystems where practical.
- Protect secrets.
- Avoid privileged containers.
- Scan images for vulnerabilities.

**8. Docker Compose**

- Define multiple application services.
- Configure service dependencies.
- Create dedicated networks.
- Configure persistent volumes.
- Manage the complete application lifecycle.

**9. Documentation**

Create a technical report documenting:

- Application architecture.
- Dockerfile configuration.
- Compose configuration.
- Image management.
- Storage architecture.
- Network architecture.
- Resource restrictions.
- Security controls.
- Problems encountered.
- Troubleshooting procedures.
- Lessons learned.

**Final Verification:**

Before considering the challenge complete, verify that:

- All required containers start successfully.
- Application services can communicate.
- Only intended ports are exposed.
- Persistent data survives container recreation.
- Resource limits are configured and verified.
- Containers run with appropriate privileges.
- Images have been scanned.
- Secrets are not embedded in image layers.
- Logs are accessible.
- The environment can be stopped and recreated successfully.

### Knowledge Check

Answer the following questions to evaluate your understanding of containerization and Docker.

1. What is containerization, and how does it differ from virtualization?
2. What is the role of the Docker Engine?
3. What is the difference between a Docker image and a container?
4. What happens during the container lifecycle?
5. What is the purpose of a Dockerfile?
6. What is the difference between a bind mount and a named volume?
7. What are Docker storage drivers responsible for?
8. What is the difference between the bridge, host, and none network drivers?
9. What is the purpose of publishing container ports?
10. What are containerd and runc?
11. What are OCI image and runtime specifications?
12. What are Linux namespaces, and how do they isolate processes?
13. What are cgroups, and how do they control resource usage?
14. What is the difference between Linux capabilities and traditional root privileges?
15. What is seccomp, and how does it improve container security?
16. What is the purpose of Docker Compose?
17. How can CPU, memory, and process limits be applied to containers?
18. What is the difference between ulimits and cgroups?
19. Why should containers run as non-root users whenever possible?
20. Why should sensitive credentials never be embedded in Docker images?
21. What is the purpose of vulnerability scanning?
22. Why should privileged containers generally be avoided?
23. How can container networks improve application isolation?
24. What is the purpose of a Software Bill of Materials (SBOM)?
25. What security controls should be applied before deploying containers to production?

---

**Goal:** Develop practical containerization skills by understanding Docker architecture and runtimes, building and managing container images and containers, configuring persistent storage and networking, exploring Linux namespaces and cgroups, managing resource limits and privileges, deploying multi-container applications with Docker Compose, and applying security best practices to build, operate, and maintain reliable containerized environments.

<p align="right">
  <a href="../Day-14/README.md">← Day 14</a>
  &nbsp; | &nbsp;
  <a href="#day-15--containerization">Back to top ↑</a>
</p>
