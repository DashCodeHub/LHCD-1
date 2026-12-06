# LHCD-1 — LUCENT Heterogeneous Cluster Design

A 40-node heterogeneous compute cluster that combines **CPU, GPU and FPGA** nodes in one rack, designed and built for
the LUCENT Lab at The University of Texas at San Antonio. Unlike a homogeneous cluster, LHCD-1 lets each workload
run on the hardware that suits it best. It is designed as a testbed for distributed ML, interconnect research and teaching.

<p align="center">
  <img src="images/lhcd1-rack.jpg" alt="LHCD-1 rack, front view" width="380">
  &nbsp;&nbsp;
  <img src="images/lhcd1-closeup.jpg" alt="LHCD-1 close-up of the FPGA and GPU nodes" width="380">
</p>
<p align="center"><em>Left: the full rack. Right: Xilinx PYNQ-Z2 FPGA boards (top) and NVIDIA Jetson Orin Nano GPU nodes (middle).</em></p>

---

## At a glance

| | |
|---|---|
| **Compute nodes** | 40: 24 × Raspberry Pi 5, 8 × NVIDIA Jetson Orin Nano, 8 × Xilinx PYNQ-Z2 |
| **Control nodes** | 1 master node, 1 monitoring node (both Raspberry Pi 5, 8 GB) |
| **Network** | Ubiquiti UniFi 48-port gigabit PoE+ switch (layer 2+, 70 Gbps switching capacity) |
| **Shared storage** | 4 TB Samsung T9 SSD on the master node, exported to every node over NFS |
| **Power** | 2 × Tripp Lite PDUMV20NETLX 1920 W switched PDUs with network outlet control |
| **Rack** | Rocstor 42U open-frame rack with rack fans, DIN rails and 1U Pi mounts |
| **Status** | Complete and in use for research and teaching |

## Hardware

| Nodes | Board | Key specs | Local storage | Boots from |
|---|---|---|---|---|
| N1 – N24 (CPU) | Raspberry Pi 5 | 4-core Arm Cortex-A76, 8 GB RAM | 256 GB NVMe (Raspberry Pi SSD Kit) | NVMe SSD, or network boot from the master |
| N25 – N32 (GPU) | NVIDIA Jetson Orin Nano Dev Kit | 6-core Cortex-A78AE, 1024-core Ampere GPU, 8 GB LPDDR5 | 1 TB Samsung 990 PRO NVMe | NVMe SSD, flashed from the master |
| N33 – N40 (FPGA) | AUP Xilinx PYNQ-Z2 | Zynq XC7Z020: dual-core Cortex-A9 + programmable logic | 32 GB microSD | microSD (no network boot on Zynq-7000) |
| MN (master) | Raspberry Pi 5 | 8 GB RAM | 256 GB NVMe + 4 TB NFS export | NVMe SSD |
| Monitoring | Raspberry Pi 5 | 8 GB RAM | 256 GB NVMe | NVMe SSD |

Every board has active cooling: official Raspberry Pi 5 active coolers, speed-adjustable fans on the Jetsons, and
fans on the PYNQ boards.

## Wiring diagram

<p align="center">
  <a href="images/lhcd1-wiring-diagram-full.jpg">
    <img src="images/lhcd1-wiring-diagram.jpg" alt="LHCD-1 wiring diagram: nodes, switch ports and PDU outlets" width="900">
  </a>
</p>
<p align="center"><em>Every node mapped to its switch port and PDU outlet. Click for the full-resolution version.</em></p>

### Network
- All compute nodes and the master node connect to the **Ubiquiti 48-port gigabit switch**, with switch ports
  labeled to match node IDs so any cable can be traced at a glance.
- Color-coded Cat-6 patch cables: 3 ft red and 1 ft yellow runs.
- Measured between nodes: **937–941 Mbps** throughput and **0.13–0.21 ms** round-trip latency.
- The **monitoring node** reaches the master over a dedicated point-to-point link (USB 3.0-to-gigabit Ethernet
  adapter), so the cluster can be administered even when the master is isolated from outside networks.

### Power and monitoring
- Two **Tripp Lite 1920 W, 24-outlet switched PDUs** on a 120 V / 20 A circuit power the whole rack.
- Both PDUs are networked to the monitoring node, which polls them over **SNMP** for per-outlet current draw and
  outlet status, and logs power over time for energy analysis.
- A **temperature and humidity sensor** on the monitoring node logs rack conditions.

### Storage
- The master node mounts the 4 TB Samsung T9 SSD and exports it over **NFS** for shared datasets, code, model
  checkpoints and logs.
- Each node also has fast local storage: 256 GB NVMe on every Pi, 1 TB NVMe on every Jetson.

### Rack and cooling
- Rocstor 42U open-frame rack; Raspberry Pis sit in UCTRONICS 1U mounts (five per unit), and the Jetsons and
  PYNQ boards are clipped onto DIN rails.
- Four Pyle PFN41 4-fan rack units move air across the stack; gooseneck LED lights help when working inside the rack.

## Software

| Layer | Tools |
|---|---|
| Operating systems | Raspberry Pi OS (64-bit) or Ubuntu 22.04 on the Pis · Ubuntu with JetPack (CUDA, cuDNN, TensorRT) on the Jetsons · PYNQ image on the FPGAs |
| Parallel programming | OpenMPI / MPICH, OpenMP, CUDA, Vitis HLS, PyTorch, TensorFlow |
| Scheduling and orchestration | SLURM, Docker, Kubernetes |
| Provisioning | Ansible, Fabric |
| Messaging | gRPC, ZeroMQ |
| Monitoring and logging | Prometheus + Grafana, SNMP (PDUs), ELK stack (in progress) |

## Repository contents

| Path | What it is |
|---|---|
| [`docs/LHCD-1_Setup_and_Operations_Guide.pdf`](docs/LHCD-1_Setup_and_Operations_Guide.pdf) | Step-by-step setup: OS install, master node, NFS, SSDs, network boot, Jetson flashing, PYNQ boot, monitoring node, PDUs, software stacks, future fiber and optical-switch upgrades |
| [`docs/LHCD-1_Research_and_Teaching_Plan.pdf`](docs/LHCD-1_Research_and_Teaching_Plan.pdf) | Planned experiments and educational use |
| [`hardware/bill-of-materials.csv`](hardware/bill-of-materials.csv) | Full parts list with quantities, vendors, unit prices and links |
| [`images/`](images) | Rack photos and the wiring diagram |

## Research use

LHCD-1 was built as a platform for:
1. **Distributed ML on heterogeneous hardware**: task allocation, synchronization and load balancing when nodes differ
   in architecture, memory and compute.
2. **A photonic and electronic interconnect testbed**: benchmarking latency, throughput and energy of photonic,
   electronic and hybrid interconnects.
3. **Edge-deployable language models**: lightweight, hardware-aware models for decentralized AI.
4. **Network-topology studies**: on-chip and off-chip interconnect topologies under realistic traffic.

## Teaching

LHCD-1 is also a teaching platform. I use it in class to show students how to design a cluster, and the lab plans
to open it to high school, undergraduate and graduate students for hands-on learning.

## Credits

Design and build led by **Priyabrata Dash** (Ph.D. student, Computer Engineering, UTSA) in the LUCENT Lab, with
funding from **Dr. Dharanidhar Dang**. Setup guide by Prince Patel, Priyabrata Dash, Ethan Glatz and Dharanidhar Dang.
