# VyOS Ansible Network Automation Lab

Use Ansible to change the settings of four virtual routers with one command, and prove the change worked by saving each router's routing table before and after.

## Table of contents

1. [Overview](#1-overview)
2. [What you will learn](#2-what-you-will-learn)
3. [What you will build](#3-what-you-will-build)
4. [Prerequisites](#4-prerequisites)
5. [Quick start](#5-quick-start)
6. [Step by step](#6-step-by-step)
7. [How to know it works](#7-how-to-know-it-works)
8. [Project layout](#8-project-layout)
9. [Key terms in plain words](#9-key-terms-in-plain-words)
10. [Limits of this project](#10-limits-of-this-project)
11. [Cleaning up](#11-cleaning-up)
12. [License](#12-license)

## 1. Overview

### The story
Imagine a company with many routers. A new office network (`10.4.99.0/24`) is added behind the last router, and every router in the chain now needs to know how to reach it. Logging in to each router by hand is slow and easy to get wrong. A network engineer would use automation instead: write the change down once and let a tool apply it everywhere.

This project does exactly that with **Ansible**, a tool that connects to many devices and applies the same instructions to all of them. Before and after the change, it saves each router's routing table to a text file, so you can compare the two and see that the change really happened.

### The routers
The routers run **VyOS**, a router operating system, inside Docker containers. That means no router hardware is needed: everything runs on your own computer.

## 2. What you will learn

- What a static route is and why routers need them
- How Ansible logs in to several routers and sends commands to all of them
- How to keep settings (variables) separate from instructions (playbooks and roles)
- How to capture the state of a network before and after a change, as evidence

## 3. What you will build

Four routers in a chain, plus a control computer that runs Ansible:

```mermaid
flowchart LR
    A[Ansible control host] -- SSH, management network 172.30.0.0/24 --> R1
    A --> R2
    A --> R3
    A --> R4
    R1 ---|172.31.12.0/29| R2
    R2 ---|172.31.23.0/29| R3
    R3 ---|172.31.34.0/29| R4
```

| Network | What it is for |
|---|---|
| `172.30.0.0/24` | The management network. Ansible uses it to log in to the routers. |
| `172.31.12.0/29` | The link between r1 and r2 |
| `172.31.23.0/29` | The link between r2 and r3 |
| `172.31.34.0/29` | The link between r3 and r4 |

> **Lab password note.** The login `vyos` / `vyos` is the default for the public VyOS image and is used only inside this isolated lab on your own computer. Never reuse it anywhere real.

## 4. Prerequisites

### Your computer
Linux, macOS, or Windows with WSL2 and Ubuntu.

### Software to install first
| Software | Why you need it |
|---|---|
| Docker and Docker Compose | Runs the four routers |
| Python 3 with `venv` | Holds Ansible in its own tidy folder |
| Ansible | Applies the changes to the routers |
| `sshpass` | Lets Ansible log in with a password |
| Git | Downloads this project |

### What you should already know
Basic terminal use. It helps to know what an IP address is. Routing and Ansible are explained here.

## 5. Quick start

```bash
git clone https://github.com/Xanquisher/vyos-ansible-network-automation-lab.git
cd vyos-ansible-network-automation-lab/vyos-static-route-lab

python3 -m venv venv
source venv/bin/activate
pip install ansible
sudo apt update
sudo apt install -y sshpass

docker compose up -d
docker compose ps          # r1 to r4 should all be running
```

After this, the four routers are running and Ansible can reach them. Continue with the steps below.

## 6. Step by step

Run every command from the `vyos-static-route-lab` folder.

**Step 1. Apply the baseline settings (optional but recommended).** This sets common things such as hostnames and the SSH service.
```bash
ansible-playbook playbooks/baseline.yml
```

**Step 2. Add the starting static routes.** This gives the routers basic reachability to each other's networks. Ansible builds `set protocols static route ...` commands from `group_vars/routers.yml` and applies them on each router.
```bash
ansible-playbook playbooks/routes_init.yml -e "route_phase=init"
```

**Step 3. Save the routing tables BEFORE the change.**
```bash
ansible-playbook playbooks/verify.yml -e verify_phase=before
```
This creates `outputs/before/r1_route.txt` up to `r4_route.txt`.

**Step 4. Make the change.** Add a route to a network that is not directly attached, `10.4.99.0/24`, which sits behind r4. r1 reaches it through r2 and r3.
```bash
ansible-playbook playbooks/route_change.yml -e "route_phase=change"
```

**Step 5. Save the routing tables AFTER the change.**
```bash
ansible-playbook playbooks/verify.yml -e verify_phase=after
```
This creates `outputs/after/r1_route.txt` up to `r4_route.txt`.

## 7. How to know it works

Open the saved files and compare them:

```bash
cat outputs/before/r1_route.txt
cat outputs/after/r1_route.txt
```

- The **before** files show each router's routing table after the starting routes but before the change.
- The **after** files show the tables once the new route for `10.4.99.0/24` has been added. The route should appear on r1, r2 and r3, each pointing at the next router along the chain.
- The Ansible output also prints the exact `set protocols static route 10.4.99.0/24 next-hop ...` commands it ran on each router.

> **Why not use ping to check?** This lab uses a rolling VyOS image whose ping helper (`vyos-op-run ping`) returns an internal error. So the check is done with routing table snapshots and the Ansible logs instead of automatic ping tests.

## 8. Project layout

| Where | What is in it |
|---|---|
| `docker-compose.yml` | Defines the four router containers and their networks |
| `inventories/hosts.ini` | The list of routers Ansible should manage |
| `group_vars/routers.yml` | The settings: the starting routes and the new route for each router |
| `roles/baseline/` | The baseline settings (hostname, SSH, common settings) |
| `roles/routes/` | Builds the static route commands from the settings and applies them |
| `playbooks/baseline.yml` | Runs the baseline role on every router |
| `playbooks/routes_init.yml` | Adds the starting routes |
| `playbooks/route_change.yml` | Adds the route to the non-adjacent network |
| `playbooks/verify.yml` | Saves `show ip route` from every router |
| `outputs/before/`, `outputs/after/` | The saved routing tables |

## 9. Key terms in plain words

| Term | What it means |
|---|---|
| **Router** | A device that decides where network traffic goes next. |
| **Static route** | A route written in by hand: "to reach network X, send traffic to router Y." |
| **Next hop** | The next router on the way to a destination. |
| **Routing table** | A router's list of known networks and how to reach them. |
| **VyOS** | A router operating system. Here it runs in containers. |
| **Ansible** | A tool that applies the same settings to many devices. |
| **Playbook** | A file of instructions for Ansible. |
| **Role** | A reusable group of Ansible tasks. |
| **Inventory** | The list of devices Ansible manages. |
| **Docker Compose** | Starts several containers together from one file. |

## 10. Limits of this project

- Only **static routes** are used, with no routing protocol such as BGP or OSPF. A routing protocol is covered in the separate [Containerlab network lab](https://github.com/Xanquisher/containerlab-network-lab).
- The check is done by **reading routing tables**, not by automatic ping tests, because the ping helper in this image is broken.
- The login is the **default lab password** and must never be reused.

## 11. Cleaning up

```bash
docker compose down
deactivate        # leave the Python environment
```

## 12. License

No license has been chosen yet.
